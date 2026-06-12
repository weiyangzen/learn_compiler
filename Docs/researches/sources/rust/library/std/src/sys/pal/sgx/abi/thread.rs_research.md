# Research: sources/rust/library/std/src/sys/pal/sgx/abi/thread.rs

## Purpose
Returns the current SGX thread identifier as a Fortanix TCS handle.

## Important APIs/Data Structures
The public API is `current() -> fortanix_sgx_abi::Tcs`. It calls the assembly function `get_tcs_addr`.

## Control Flow
`current` obtains the TCS address, constructs a `Tcs` with `Tcs::new`, and aborts if the address is zero.

## Dependencies
Depends on `fortanix_sgx_abi::Tcs`, assembly export `get_tcs_addr`, and `rtabort!`.

## Integration Points
Used by SGX threading and synchronization code as a unique per-running-thread ID.

## Risks
Correctness depends on `entry.S` saving the TCS address in GS-local storage. A zero TCS address is treated as a linker/runtime fatal error. The uniqueness guarantee is tied to active enclave TCS allocation.

## Test/Build Signals
SGX runtime tests should compare repeated `current` calls within one thread and across secondary TCS threads. Build validates the extern assembly symbol.
