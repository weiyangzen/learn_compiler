# Research: sources/rust/library/compiler-builtins/builtins-test/tests/mem.rs

## Purpose
This file tests memory intrinsics `memcpy`, `memmove`, `memset`, and `memcmp` for correctness, overlap behavior, alignment behavior, and bounds-sensitive pointer access.

## Important APIs/Data Structures
It imports `compiler_builtins::mem::{memcmp, memcpy, memmove, memset}`. Helpers include `WORD_SIZE`, `AlignedStorage<N>`, and `gen_arr<N>()` for aligned deterministic byte arrays.

## Control Flow
Small fixed tests check exact byte layouts and return pointers. Larger tests copy across page-sized buffers and verify guard fields. Misaligned/aligned memmove and memset tests compare against `copy_within` or `core::ptr::write_bytes`. `memcmp` tests iterate equal and differing prefixes, reducing the loop size under Miri.

## Dependencies
The file depends on unsafe pointer operations, array comparisons, `core::mem::size_of`, and compiler-builtins memory functions.

## Integration Points
These intrinsics are runtime symbols used by compiler-generated code and by ARM AEABI wrappers in `arm.rs`. The Miri CI script targets this test specifically because raw pointer validity is central here.

## Risks
Unsafe pointer arithmetic can hide out-of-bounds bugs unless Miri runs. Alignment-sensitive fast paths may behave differently with `mem_unaligned` cfg. `memcpy` overlap tests use overlapping arrays even though C `memcpy` overlap is generally undefined, so interpretation must follow this crate’s intended implementation behavior.

## Test/Build Signals
Covered by `builtins-test`; `ci/miri.sh` runs only `mem` tests for x86_64, armv7, and s390x with Tree Borrows enabled.
