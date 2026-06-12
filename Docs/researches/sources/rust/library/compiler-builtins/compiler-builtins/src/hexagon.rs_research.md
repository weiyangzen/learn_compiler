# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/hexagon.rs

## Purpose
This module provides Hexagon-specific cache clearing and includes a large set of Hexagon assembly runtime implementations.

## Important APIs/Data Structures
It defines `CACHE_LINE_SIZE = 32` and intrinsic `__clear_cache(start, end)`. It includes many assembly files via `global_asm!`, including common entry/exit helpers, float math routines, division/modulo routines, and memcpy routines.

## Control Flow
`__clear_cache` aligns the start address down to a cache line, cleans/invalidates data cache lines across the range, invalidates instruction cache lines across the range, and executes `isync`. The rest of the file has compile-time inclusion flow through `global_asm!`.

## Dependencies
It depends on `core::arch::{asm, global_asm}`, Hexagon cache instructions (`dccleaninva`, `icinva`, `isync`), and assembly files under `src/hexagon/`.

## Integration Points
The included assembly supplies Hexagon implementations for runtime libcalls. `__clear_cache` supports generated-code or self-modifying-code scenarios requiring I-cache coherence.

## Risks
Cache line size and instruction sequences are architecture-specific. Missing or incompatible included assembly files fail builds. Cache maintenance loops assume valid address ranges and pointer ordering.

## Test/Build Signals
Hexagon target builds are the main signal. Symbol-check can catch missing/duplicate exported symbols from included assembly.
