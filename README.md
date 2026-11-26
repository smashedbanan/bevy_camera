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
  own order was arbitrary too. `visibility_propagation_on_every_thread` checks it with the pool
  running (`cargo test --lib --features bevy_ecs/multi_threaded visibility_propagation_on_every_thread`;
  the crate's own tests leave `multi_threaded` off, where `par_iter` runs on one thread).
  [ExtractMeMaybe#919](https://github.com/smashedbanan/ExtractMeMaybe/issues/919) has the
  measurements.
