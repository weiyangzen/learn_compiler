# Research: sources/rust/src/tools/lld-wrapper/src/main.rs

## Purpose
`main.rs` wraps `rust-lld` so compiler drivers that cannot pass `-flavor` as the first arguments can still invoke the bundled linker through flavor-specific executable names.

## Important APIs/data structures
Key items are `UnwrapOrExitWith`, `get_rust_lld_path`, `get_lld_flavor`, `get_rust_lld_command`, platform-specific `exec_lld`, and `main`.

## Control flow
The wrapper determines its current executable path, finds `rust-lld` in the parent directory, maps its executable stem to an LLD flavor (`gnu`, `darwin`, `link`, or `wasm`), prepends `-flavor <flavor>`, appends original arguments, then either `exec`s on Unix or spawns/waits and exits with the child code on non-Unix.

## Dependencies
It depends only on standard environment, path, process, display, and platform extension APIs.

## Integration points
It supports `-Clink-self-contained=+linker` scenarios where gcc/clang invoke an LLD-named program. It expects `rust-lld` to live one directory above the wrapper executable directory.

## Risks
Unsupported executable names exit with an error. Directory assumptions are strict. Non-Unix child termination without an exit code is treated as an error and may not preserve signal semantics.

## Test/build signals
No direct tests are present. Signals are successful link jobs for supported wrapper names and clear `lld-wrapper:` diagnostics for invalid installation layouts.
