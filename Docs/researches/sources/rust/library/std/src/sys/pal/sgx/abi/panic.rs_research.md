# Research: sources/rust/library/std/src/sys/pal/sgx/abi/panic.rs

## Purpose
Provides a debug-mode panic output sink for SGX enclaves that writes into a userspace buffer.

## Important APIs/Data Structures
`SgxPanicOutput(Option<&'static mut UserRef<[u8]>>)` implements `io::Write`. It uses extern `take_debug_panic_buf_ptr` and `DEBUG`. `empty_user_slice` creates a zero-length user slice sentinel.

## Control Flow
`new` returns `None` unless debug mode is enabled. On first write, `init` takes the debug buffer pointer from TCS local storage and wraps it as a 1024-byte `UserRef<[u8]>`, or an empty slice if absent. `write` copies as much source data as fits into user memory and advances the stored slice.

## Dependencies
Depends on SGX usercall `UserRef`, assembly export `take_debug_panic_buf_ptr`, debug metadata symbol, and SGX-safe user memory copy.

## Integration Points
Used by `exit_with_code` and panic-related SGX runtime paths to expose diagnostics outside the enclave in debug mode.

## Risks
The fallback creates a user slice from address `1` with length zero, relying on zero-length behavior. Output is limited to 1024 bytes. Writes operate on untrusted userspace memory and depend on `UserRef` checks/copy mitigations.

## Test/Build Signals
Runtime SGX debug tests should cover debug disabled, null debug buffer, non-null buffer, truncation, multiple writes, and nonzero exit messages.
