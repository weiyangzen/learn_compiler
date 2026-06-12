# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/memcpy_likely_aligned.s

## Purpose
Provides Hexagon memcpy helpers for likely aligned memory: `__hexagon_memcpy_likely_aligned_min32bytes_mult8bytes` and `__hexagon_memcpy_dwloop`, plus a QDSP alias for the first helper.

## Important APIs/Data Structures
The routines use destination/source/count registers, doubleword memory operations (`memd`), and hardware loop constructs. A local `.Lmemcpy_call` tail-jumps to `memcpy@PLT` for fallback behavior.

## Control Flow
The min32/multiple-of-8 helper copies doublewords in an optimized loop for sufficiently large aligned lengths. `__hexagon_memcpy_dwloop` provides another doubleword loop variant. The fallback label branches to the general `memcpy` implementation when assumptions do not hold.

## Dependencies
Depends on `FUNCTION_BEGIN`/`FUNCTION_END`, Hexagon doubleword load/store instructions, loop instructions, and the external `memcpy` symbol for fallback.

## Integration Points
Used by Hexagon target libraries or compiler-generated memcpy lowering for aligned copies. The QDSP alias preserves external naming compatibility.

## Risks
Correctness depends on caller preconditions: minimum size, multiple-of-eight length, and likely alignment. If fallback routing is wrong, small or unaligned copies may read/write invalid bytes.

## Test/Build Signals
Build should resolve `memcpy@PLT` and export both helpers plus the alias. Tests should cover exactly 32 bytes, larger multiples of 8, misaligned fallback cases, and comparisons against generic `memcpy`.
