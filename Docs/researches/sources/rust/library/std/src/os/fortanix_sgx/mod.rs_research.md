# Research: sources/rust/library/std/src/os/fortanix_sgx/mod.rs

## Purpose

`sources/rust/library/std/src/os/fortanix_sgx/mod.rs` is the namespace facade for `x86_64-fortanix-unknown-sgx`, exposing SGX usercalls, memory/thread ABI helpers, architectural instructions, FFI, and SGX I/O extensions.

## Important APIs and Data Structures

- Public modules: `usercalls`, `alloc`, `raw`, `mem`, `arch`, `ffi`, `io`, `thread`.

## Control Flow

- Compilation enters this file when the top-level `std::os` cfg selects the platform module.
- The file exposes submodules with `pub mod` blocks or compatibility wrappers that re-export shared implementations.

## Dependencies

- Direct imports/re-exports include `pub use crate::sys::abi::usercalls::*`, `pub use crate::sys::abi::usercalls::alloc::*`, `pub use crate::sys::abi::usercalls::raw::{`, `pub use crate::sys::abi::mem::*`, `pub use crate::sys::abi::thread::current`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.

## Integration Points

- Integrated from `sources/rust/library/std/src/os/mod.rs` through target cfg selection.
- Provides the public path root for sibling modules such as `fs`, `net`, `process`, `raw`, `ffi`, or `io`.

## Risks

- Incorrect module visibility breaks unstable SGX import paths such as `std::os::fortanix_sgx::usercalls`, `mem`, `thread`, `arch`, `ffi`, or `io`.
- Re-exported ABI modules must stay aligned with `crate::sys::abi`; stale usercall constants or type aliases would break enclave host-call interop.
- The module is gated by `sgx_platform`, so docs and builds must preserve the intended unstable API surface.

## Test and Build Signals

- Build and rustdoc signals are import-path checks for every public module and target-specific documentation cfg rendering.
- A simple compile test using the advertised `std::os::<platform>` paths catches most facade regressions.
