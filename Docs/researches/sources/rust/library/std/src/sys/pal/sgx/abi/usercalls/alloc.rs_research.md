# Research: sources/rust/library/std/src/sys/pal/sgx/abi/usercalls/alloc.rs

## Purpose
Defines safe wrappers for SGX userspace memory allocation and copying across the enclave boundary.

## Important APIs/Data Structures
Unsafe traits `UserSafeSized`, `UserSafe`, and `UserSafeCopyDestination` define what can be copied to/from userspace. `UserRef<T>` is a transparent reference to user memory, and `User<T>` owns user-allocated memory. Helper iterators `Iter` and `IterMut` traverse user slices. Low-level copy functions are `copy_to_userspace` and `copy_from_userspace`.

## Control Flow
`User::new_uninit_bytes` allocates user memory through a usercall and validates pointer shape. Constructors wrap raw pointers after alignment, null, size, and range checks. Copy routines assert source/destination ranges, split transfers into u64-aligned middle regions plus bytewise edges, and use assembly sequences to mitigate stale data and AEPIC-style issues. `Drop` frees user memory. `UserRef` methods copy values into enclave memory or from enclave memory rather than borrowing directly.

## Dependencies
Depends on Fortanix SGX ABI types, SGX memory range classifiers, usercall `alloc`/`free`, inline assembly, pointer/slice APIs, `MaybeUninit`, `ManuallyDrop`, indexing traits, and runtime abort/assert macros.

## Integration Points
Used by SGX usercall code, panic output, and any enclave ABI code that exchanges buffers or structs with untrusted userspace.

## Risks
This file is security-critical. Unsafe trait implementations must ensure no references, fat pointers, invalid bit patterns, padding leaks, or enclave pointers cross the boundary. Pointer range checks must avoid overflow. Assembly copy mitigations must remain aligned with Intel guidance. `UserRef` mutable references are not exclusive because userspace may mutate concurrently, so callers must copy and validate before use.

## Test/Build Signals
SGX tests should cover zero-length buffers, aligned and unaligned copies, range rejection, raw pointer constructors, slice indexing, ownership/free behavior, byte buffer copying, and trait implementations for all usercall ABI structs. Security review is required for any new `UserSafeSized` implementation.
