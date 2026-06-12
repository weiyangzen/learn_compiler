# Research: sources/rust/library/std/src/os/net/linux_ext/mod.rs

## Purpose

`sources/rust/library/std/src/os/net/linux_ext/mod.rs` is a namespace facade for network-extension-specific `std::os` functionality, deciding which submodules and compatibility aliases are visible.

## Important APIs and Data Structures

- Unstable gates appear in this file: `unstable(feature = "unix_socket_ancillary_data", issue = "76915")`.
- Stable API attributes include `stable(feature = "unix_socket_abstract", since = "1.70.0")`, `stable(feature = "tcp_quickack", since = "1.89.0")`.

## Control Flow

- Compilation enters this file when the top-level `std::os` cfg selects the platform module.
- The file exposes submodules with `pub mod` blocks or compatibility wrappers that re-export shared implementations.

## Dependencies

- Conditional compilation gates include `cfg(test)`.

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
