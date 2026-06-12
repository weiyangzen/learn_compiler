# Research: sources/rust/library/std/src/os/macos/mod.rs

## Purpose

`sources/rust/library/std/src/os/macos/mod.rs` is a namespace facade for macos-specific `std::os` functionality, deciding which submodules and compatibility aliases are visible.

## Important APIs and Data Structures

- Public modules: `fs`, `raw`.
- Stable API attributes include `stable(feature = "metadata_ext", since = "1.1.0")`, `stable(feature = "file_set_times", since = "1.75.0")`, `stable(feature = "raw_ext", since = "1.1.0")`.

## Control Flow

- Compilation enters this file when the top-level `std::os` cfg selects the platform module.
- The file exposes submodules with `pub mod` blocks or compatibility wrappers that re-export shared implementations.

## Dependencies

- Direct imports/re-exports include `pub use crate::os::darwin::fs::FileTimesExt`, `pub use crate::os::darwin::fs::MetadataExt`, `pub use crate::os::darwin::raw::*`.

## Integration Points

- Integrated from `sources/rust/library/std/src/os/mod.rs` through target cfg selection.
- Provides the public path root for sibling modules such as `fs`, `net`, `process`, `raw`, `ffi`, or `io`.

## Risks

- Incorrect module visibility breaks stable import paths such as `std::os::<platform>::fs` or `raw`.
- Compatibility modules such as iOS/macOS wrappers must preserve deprecation and stability attributes from the shared Darwin implementation.
- Top-level cfg changes in `std::os::mod` must stay aligned with these module names.

## Test and Build Signals

- Build and rustdoc signals are import-path checks for every public module and target-specific documentation cfg rendering.
- A simple compile test using the advertised `std::os::<platform>` paths catches most facade regressions.
