# Research: sources/rust/library/std/src/sys/stdio/sgx.rs

## Purpose
Implements Fortanix SGX stdio using enclave ABI file descriptors.

## Important APIs and Data Structures
Defines `Stdin`, `Stdout`, `Stderr`, `STDIN_BUF_SIZE`, `is_ebadf`, and `panic_output`. Helper `with_std_fd` temporarily wraps an ABI fd as `FileDesc`.

## Control Flow
Read and write methods call `with_std_fd`, which constructs a `FileDesc`, runs the operation, then calls `into_raw` to avoid closing the standard fd. Vectored I/O is supported. `panic_output` returns SGX panic output when available.

## Dependencies
Depends on `fortanix_sgx_abi`, `FileDesc`, and standard io traits.

## Integration Points
Selected by `stdio/mod.rs` for Fortanix SGX.

## Risks
`is_ebadf` checks `BrokenPipe` due to current SGX error mapping. The temporary fd wrapper must not close standard descriptors.

## Test and Build Signals
No local tests; SGX target builds and panic/stdout integration validate behavior.
