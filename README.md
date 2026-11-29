# bevy_camera 0.20.1, patched for ExtractMeMaybe

The `bevy_camera` 0.20.1 package as published on crates.io (upstream
[bevyengine/bevy](https://github.com/bevyengine/bevy) commit
`a0577b5c6a7b208719dd761c5c6a7a539e472a97`, path `crates/bevy_camera`; see `.cargo_vcs_info.json`),
with this README added, as the first commit, so that a `[patch.crates-io]` entry takes its
dependencies from crates.io as the published crate does. The commits after it are the changes,
each marked `emm:` in the source. Licensed as upstream: MIT or Apache-2.0 (`LICENSE-MIT`,
`LICENSE-APACHE`).

## Changes

- `visibility_propagate_system` finds the entities whose `Visibility` or `ChildOf` changed with
  `par_iter`, on every thread of the compute pool, then propagates from those few on its own
  thread as before. The `Changed` filter reads every `InheritedVisibility` entity's ticks each
  frame, and on a map of 557,000 such entities that scan alone took 1.1 ms on one thread, on the
  main world's critical path; now 0.17 ms. The result is the same in any order: an entity read
  before its changed parent is set again when the parent's visibility changes, and the query's
  own order was arbitrary too. `visibility_propagation_on_every_thread` checks it on the compute
  pool (`cargo test --lib`: a `bevy_ecs` dev-dependency turns on `multi_threaded`, without which
  `par_iter` runs on one thread). It asks for 3 compute threads, and fails if the pool, which an
  earlier test may have made, has fewer than 2.
  `visibility_propagation_skips_entities_without_visibility` checks that the scan, which fetches
  only `Entity`, still skips entities with `InheritedVisibility` but no `Visibility`, as
  upstream's `&Visibility` did.
  [ExtractMeMaybe#1137](https://github.com/smashedbanan/ExtractMeMaybe/pull/1137) has the
  measurements.
- `check_visibility_cpu_culling` scans only entities with a `VisibilityClass`, the renderables
  a view's `VisibleEntities` lists. Upstream scans every `ViewVisibility` entity once per view
  so that AABB gizmos show on entities without a class; on a map most of them are nodes that
  draw nothing (632,000 of 1.03 million on Streets of Tarkov), and the scan took 2.0 ms of the
  main world's critical path there, now 1.2 ms (both measured on builds that differ only in this
  commit). Entities without a class stay hidden:
  `reset_view_visibility` and `mark_newly_hidden_entities_invisible` still reach them, so one
  marked visible by hand still goes through upstream's lifecycle (`view_visibility_lifecycle`).
  Those two still visit every `ViewVisibility` entity, 0.4 ms a frame together on Streets.
  `check_visibility_skips_entities_without_visibility_class` checks that an entity without a
  class stays hidden and one with a class is listed.
  `check_visibility_gpu_culling` is unchanged: it reads only changed `NoCpuCulling` entities, and
  still marks one visible without a class, as upstream does.
