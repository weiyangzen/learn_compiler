# Research: sources/rust/src/bootstrap/src/utils/mod.rs

## Purpose
`utils/mod.rs` is the module declaration hub for bootstrap utility code. It groups caching, stamp files, compiler detection, change tracking, channel metadata, command execution, helpers, job management, test rendering, shared shim helpers, tarball logic, tracing, optional metrics, optional step graphs, and test-only utilities.

## Important APIs and Data Structures
This file defines no runtime data structures. Its important API surface is the set of `pub(crate) mod` declarations: `build_stamp`, `cache`, `cc_detect`, `change_tracker`, `channel`, `exec`, `helpers`, `job`, `render_tests`, `shared_helpers`, `tarball`, `tracing`, feature-gated `metrics`, feature-gated `step_graph`, and test-gated `tests`.

## Control Flow
There is no runtime control flow. Compilation control flow is governed by `cfg(feature = "build-metrics")`, `cfg(feature = "tracing")`, and `cfg(test)` attributes.

## Dependencies
The module depends on the existence and compilability of each declared child module. Feature gates determine whether optional modules must compile in a given build.

## Integration Points
`lib.rs` declares `mod utils;` and imports or re-exports items from these children. Other bootstrap modules reference utilities through `crate::utils::<module>`.

## Risks
Adding, removing, or changing visibility here affects the utility namespace for the whole bootstrap crate. Feature gates must match the gates used by callers; otherwise optional code can reference modules that were not compiled.

## Test and Build Signals
There are no direct tests. Compilation itself is the main signal: missing child files, wrong visibility, or mismatched feature gates fail during bootstrap crate build or test builds.
