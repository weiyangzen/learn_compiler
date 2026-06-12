# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/mem/impls.rs

## Purpose
Provides portable Rust implementations of memory primitives used by `memcpy`, `memmove`, `memset`, `memcmp`, `bcmp`, and `strlen`.

## Important APIs/Data Structures
Constants `WORD_SIZE`, `WORD_MASK`, and `WORD_COPY_THRESHOLD` guide word-wise operations. Public unsafe helpers are `copy_forward`, `copy_backward`, `set_bytes`, `compare_bytes`, and `c_string_length`. Additional helpers handle unaligned or partially aligned word loads.

## Control Flow
Copy routines start with byte copies to reach alignment, use word-wise loops for bulk data, and finish with tail bytes. Backward copy mirrors this from the end for overlapping ranges. `set_bytes` builds repeated-byte words. `compare_bytes` scans until difference or length end, and `c_string_length` scans for NUL.

## Dependencies
Depends on raw pointer arithmetic, `crate::support::cold_path`, target cfg `mem_unaligned`, endian cfgs, and `core::ffi::c_int`.

## Integration Points
Used by `mem/mod.rs` unless an architecture-specific implementation replaces it, such as x86_64 with `feature = "arch"`.

## Risks
All functions are unsafe and pointer-heavy. Alignment, out-of-bounds partial loads, overlapping copies, address wraparound, and avoiding recursive calls to compiler-generated memcpy are central risks.

## Test/Build Signals
Tests should cover all alignments, short and long lengths, overlapping forward/backward memmove cases, unaligned-capable and strict-alignment targets, endian behavior, compare ordering, and strings at alignment/page boundaries.
