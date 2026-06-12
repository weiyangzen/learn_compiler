# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon/fastmath2_ldlib_asm.s

## Purpose
Implements long-double-style Hexagon fast2 helper routines `__hexagon_fast2ldadd_asm`, `__hexagon_fast2ldsub_asm`, and `__hexagon_fast2ldmpy_asm`.

## Important APIs/Data Structures
The file stores multiword results through pointer arguments, using `memd(...#0)` for significand payloads and `memw(...#8)` for exponent/status words. Register pairs hold extended operands and intermediate products.

## Control Flow
The add and subtract helpers align operands, combine significands, normalize, and store the selected result; denormal paths write a fallback payload and exponent. The multiply helper forms partial products, normalizes, then stores either normal, saturated, or denormal outputs through local labels such as `.Lsat1` and `.Ldenorm1`.

## Dependencies
Depends on Hexagon packet syntax, vector/packed arithmetic, and memory store instructions. It does not use Rust-level helpers.

## Integration Points
The exported names are consumed by Hexagon fast2 long-double runtime code. The memory layout at the result pointer is an ABI between these assembly helpers and their callers.

## Risks
Pointer result layout must stay exact. Denormal and saturation paths write different registers to the same output slots, so register lifetime mistakes would silently corrupt long-double arithmetic.

## Test/Build Signals
Assembly should export the three function symbols. Tests should exercise add/sub alignment extremes, multiplication saturation, denormal output, result-pointer writes, and compatibility with any C/Rust caller expecting the 12-byte result structure.
