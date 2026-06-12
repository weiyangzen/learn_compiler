# Research: sources/rust/library/std/src/sys/pal/sgx/abi/mem.rs

## Purpose
Provides SGX enclave memory metadata helpers and range classifiers.

## Important APIs/Data Structures
Functions include `rel_ptr`, `rel_ptr_mut`, `heap_base`, `heap_size`, `image_base`, `is_enclave_range`, and `is_user_range`. Extern post-linker symbols include `ENCLAVE_SIZE`, `HEAP_BASE`, and `HEAP_SIZE`.

## Control Flow
Relative pointer helpers add offsets to `image_base`. `image_base` uses inline assembly to locate `IMAGE_BASE` by RIP-relative addressing. Range checks compute inclusive end addresses with overflow handling and compare against the enclave image range.

## Dependencies
Depends on assembly symbol `IMAGE_BASE` from `entry.S`, post-linker metadata symbols, and inline x86-64 assembly.

## Integration Points
Used by relocation and SGX usercall allocation code to verify whether pointers are inside enclave memory or userspace.

## Risks
Inlining is required to avoid relocation failure before relocation is complete. Off-by-one range handling is security-sensitive. `is_user_range` treats any range entirely outside the enclave as userspace, so callers must pair it with other trust assumptions when needed.

## Test/Build Signals
SGX builds validate symbol availability and inline assembly. Runtime tests should cover zero-length ranges, overflow boundaries, exact enclave start/end, heap metadata, and user/enclave classification.
