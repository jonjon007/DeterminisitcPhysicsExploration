# Allocation Audit — SepM.Physics

**Date:** 2026-10-16
**Scope:** `Assets/SepM.Physics/Runtime` (~3.5k lines)
**Goal:** eliminate avoidable managed allocations to reduce GC pressure in the deterministic sim loop.

## Status (2026-12-27)

| Item | Status |
|---|---|
| 1.1 Enum boxing in collider checksums | Open, low value; changes checksum values |
| 1.2 `fpq` equality | **Done** (`fce1b35`) |
| 2 Query APIs | Open, low value: BBA calls the layer queries only for certain moves and projectile ground checks, and never calls `Capsulecast` |
| 3 Serialize / Deserialize | **Done** (`d5ba991`, `fce1b35`) |

Measured in BBA's standalone (Mono) perf harness with the GC disabled, before and after `fce1b35`:

| | Before | After |
|---|---|---|
| Garbage per sim tick | ~8.6 KB | ~1.1 KB |
| Garbage per cached `Forward()` | ~420 B | 0 |
| Garbage per `PhysWorld.Serialize` | ~1.25 KB | ~0.12 KB |
| Garbage per `PhysWorld.Deserialize` | ~4.7 KB | ~1.3 KB |
| Median 8-frame rollback | ~1.33 ms | ~1.14 ms |

The slowest 1% of rollbacks did not clearly improve. All 422 BBA and package EditMode tests that ran
passed, and checksums are unchanged. `Deserialize` still allocates a new collider per object.

The sections below are the original audit; line numbers refer to the code as of 2026-10-16.

## Summary

The per-step simulation loop is **already allocation-free** in steady state. A previous
optimization pass holds up under review:

- `CollisionPoints`, `PhysCollision`, `RaycastHit`, `CapsuleStats`, `fp`/`fp3`/`fpq` are structs —
  no per-contact garbage.
- `algo.cs:182` / `algo.cs:470` use `[ThreadStatic]` scratch colliders instead of `new` per test.
- `algo.cs:264` hoists AABB face normals into `static readonly fp3[] s_aabbFaces`, and
  `FindAABBoxAABBoxCollisionPoints` unrolls the penetration search rather than building arrays.
- `SmoothPositionSolver._deltas` (`Solvers.cs:14`) and the three hash buffers
  (`PhysWorld.cs:530-532`) are reused.
- `collisions.Clear()` + `Add` reuses capacity after warmup.
- `foreach` over `List<T>` / `Dictionary.Keys` uses struct enumerators and the cached
  `KeyCollection`, so `UpdateGameObjects` is clean.

Everything remaining is **outside** the inner loop. Three buckets below, ordered by what I'd
actually do first.

---

## Phase 1 — Zero-risk one-liners (do first)

### 1.1 Enum boxing in collider checksums

**Files:** `Runtime/Physics/ICollider.cs:98-99, 219-220, 403-404, 538-539`

`Layer.GetHashCode()` and `Type.GetHashCode()` box. Enums don't override `GetHashCode`
themselves, so `constrained.callvirt` falls through to `System.Enum`'s override via a box.

That is **2 boxes per collider per checksum**. If `PhysWorld.Checksum` is taken every frame for
rollback, 100 objects is ~200 boxes/frame — roughly 290 KB/s of pure garbage at 60 Hz.

**Fix:** cast before hashing.

```csharp
hashCode = hashCode * -1521134295 + ((int)Layer).GetHashCode();
hashCode = hashCode * -1521134295 + ((int)Type).GetHashCode();
```

`bool`, `uint`, `fp`, `fp3` all override `GetHashCode` properly and are fine as-is.

> Note: this changes the hash *values*, so any stored/golden checksums need regenerating.
> It does not change determinism — `((int)e).GetHashCode()` is still a pure function of the value.

### 1.2 `fpq` has no `Equals` — DONE

> The "currently costs nothing" claim below is wrong for BBA, whose character and camera code calls
> `Forward()` / `Right()` / `Up()` throughout. `==` / `!=` were left out on purpose: `fpq == fpq` already
> compiles through the implicit `Quaternion` cast, so adding them would silently change its meaning.

**File:** `Runtime/Math/MathTypes.cs`

`fpq` overrides `GetHashCode` and `ToString` but neither implements `IEquatable<fpq>` nor
overrides `Equals`. So `PhysTransform.cs:57` (`Rotation.Equals(_cachedRotation)` inside
`RefreshDirectionCache`) boxes the argument and falls into `ValueType.Equals`'s reflective field
walk — which boxes again per field, because `fp` overrides `Equals` and therefore defeats the
bitwise fast path.

**Currently costs nothing:** `Right()` / `Forward()` / `Up()` have no runtime callers (only a
commented-out line in `Tests/Editor/UtilitiesTests.cs:203`). But it detonates the moment a
controller asks for a facing vector per frame.

**Fix:** implement `IEquatable<fpq>`, override `Equals(object)`, add `==` / `!=`. ~10 lines.

---

## Phase 2 — Public query APIs reachable per-frame

These are allocation-free to *use* once they have buffer overloads; a character controller calling
them each tick is the realistic hot path.

| Site | Allocates | Fix |
|---|---|---|
| `PhysWorld.cs:60` `GetPhysObjectsOfLayers` | closure + delegate + `List` + array (4) | add `List<PhysObject> results` overload; index `m_objects` directly, no lambda |
| `PhysWorld.cs:256` `GetAllPhysObjectsInLayer` | closure + delegate + `List` (3) | same |
| `algo.cs:339` `Capsulecast` | `new CapsuleCollider` per call | `[ThreadStatic]` scratch capsule — the pattern already at `algo.cs:182` / `algo.cs:470` |
| `algo.cs:408,415` `RaycastAll` overloads | `List<RaycastHit>`; the single-object overload also allocates a throwaway `new List<PhysObject>{ physObj }` | the alloc-free `RaycastAll(..., List<RaycastHit> results)` at `algo.cs:420` already exists — keep the wrappers, but give the single-object path a `ThreadStatic` one-element list |

Keep the allocating convenience overloads for editor/test ergonomics; just make sure the
buffer-taking variants exist and are what runtime code calls.

---

## Phase 3 — Serialize / Deserialize — DONE

> The gate is met: GGPO saves state every frame in BBA. `FindGameObjectById` was fixed with a per-restore
> lookup and at most one scene scan, not the reverse map suggested below. `CollisionMatrix.Deserialize` also
> reuses its rows now.

Given `Subscriber.Step(timestep, inputs)`, `Checksum`, and the `Serial` interface, this package
looks built for rollback netcode. If snapshots are taken every frame, these matter more than
Phases 1-2 combined:

- **`PhysWorld.cs:377-380` (`Serialize`)** — builds a throwaway `Dictionary` via
  `.Where().ToDictionary()` plus a `Keys.ToList()`, every snapshot.
  *Fix:* reuse a member `List<uint>` of valid keys, sort in place.

- **`PhysWorld.cs:418-423` (`Deserialize`)** — `Select().ToArray()` for the transform array, then
  `FirstOrDefault` with a capturing closure **inside the loop**: O(n²) *and* an allocation per
  object.
  *Fix:* `m_objectsById` is rebuilt five lines earlier — reuse it for parent lookup.

- **`PhysWorld.cs:450`** — allocates a fresh `objectsMap` every deserialize.
  *Fix:* `Clear()` and refill.

- **`PhysWorld.cs:464`** — `.Except()` builds a `HashSet`.
  *Fix:* reused scratch set, or mark-and-sweep with a flag.

- **`PhysWorld.cs:63-64` `FindGameObjectById`** — calls
  `GameObject.FindObjectsByType<GameObject>`, allocating an array of **every GameObject in the
  scene**, once per entry being restored. This is the single most expensive thing in the package.
  *Fix:* maintain a reverse `ulong -> GameObject` map, populated in `AssignGameObject`.

**Gate:** confirm snapshots actually happen per-frame before investing here. Land it as its own
commit and verify against the existing determinism tests (`Tests/Editor/PhysObjTests.cs`,
`Tests/Editor/PhysWorldTests.cs`) — the whole point of these paths is bit-exact round-tripping.

---

## Not worth changing (necessary or correctly scoped)

- `Tuple<GameObject, PhysObject>` returns from `CreateSphereObject` / `CreateCapsuleObject` /
  `CreateAABBoxObject`, and `MCapsule.CreateMCapsule` — object spawn is already a GC event; one
  tuple is noise. A `readonly struct` return would be free but breaks the API for no real gain.
- `CollisionMatrix` ctor's `Enumerable.Repeat(...).ToArray()` — once per world.
- `CleanUp`'s LINQ (`PhysWorld.cs:90-110`) — teardown path, and it calls `GameObject.Destroy`
  anyway.
- `collisions` / `m_objects` list growth — amortizes to zero. Pre-sizing in the ctor would remove
  early-frame spikes if that shows up in a profile.

---

## Suggested commit split

1. **Phase 1 + Phase 2** — mechanical, zero behavior change beyond checksum values.
2. **Phase 3** — separate, gated on confirming per-frame serialization, verified against the
   determinism tests.

## Verification

- `Tests/Editor/PhysObjTests.cs`, `Tests/Editor/PhysWorldTests.cs`, `Tests/Editor/AlgoTests.cs`,
  `Tests/Editor/CollisionMatrixTests.cs` must stay green.
- Regenerate any stored checksums after 1.1.
- Confirm with the Unity Profiler (GC Alloc column, Deep Profile on) that `PhysWorld.Step` and
  `PhysWorld.Checksum` report 0 B/frame.
