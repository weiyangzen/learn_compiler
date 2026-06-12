# Research: sources/rust/library/std/src/sys/thread_local/destructors/linux_like.rs

## Purpose
`thread_local/destructors/linux_like.rs` registers thread-local storage destructors on Linux-like targets using the platform destructor registration hook. It adapts Rust TLS destructor callbacks to the ABI expected by the C runtime.

## Important APIs/Data Structures
- `unsafe fn register(t: *mut u8, dtor: unsafe extern "C" fn(*mut u8))`.
- Uses `transmute` to adapt destructor function pointer types where the platform API expects a different signature.

## Control Flow
Registration passes the TLS object pointer and destructor callback to the Linux-like runtime destructor mechanism. The destructor is later invoked by the runtime at thread exit.

## Dependencies
- `crate::mem::transmute`.
- Platform TLS destructor registration symbols in the surrounding target configuration.

## Integration Points
- Used by the `std` thread-local runtime for targets with Linux-like destructor support.
- Complements guard/list fallback implementations on other targets.

## Risks
- Function pointer transmutation must match the platform ABI exactly.
- Registration is unsafe because the TLS object and destructor must remain valid until thread exit.

## Test/Build Signals
- TLS destructor tests should verify callbacks run at thread exit on Linux-like targets.
- ABI-sensitive builds should catch signature mismatches during linking or runtime.
