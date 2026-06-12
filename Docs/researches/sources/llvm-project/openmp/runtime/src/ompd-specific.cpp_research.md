# Research: sources/llvm-project/openmp/runtime/src/ompd-specific.cpp

## Purpose
This file implements libomp's OMPD debug-support side tables and breakpoint hooks when `OMPD_SUPPORT` is enabled. It exports runtime layout metadata so an external debugger can inspect libomp data structures.

## Important APIs/data structures
Macro expansions from `OMPD_FOREACH_ACCESS`, `OMPD_FOREACH_BITFIELD`, and `OMPD_FOREACH_SIZEOF` define global `uint64_t` symbols for member offsets, member sizes, bitfield masks, and type sizes. Other globals include `ompd_dll_locations`, `ompd_state`, `ompd_env_block`, and `ompd_env_block_size`. APIs include `ompd_init()`, `ompd_dll_locations_valid()`, and breakpoint marker functions such as `ompd_bp_parallel_begin()` and `ompd_bp_task_end()`.

## Control flow
`ompd_init()` runs once, computes offsets, bit masks, and sizes, derives a likely `libompd.so` path from `dladdr()` on Unix, checks `OMP_DEBUG=enabled`, enables OMPT and `OMPD_ENABLE_BP` if requested, allocates the DLL location list, and calls the validity marker. Breakpoint functions are noinline empty functions with inline assembly to resist optimization away.

## Dependencies
The file includes `ompd-specific.h`, which brings in `kmp.h` and OMP tooling types. Unix path discovery uses `dladdr`, `dlerror`, `strrchr`, `strncpy`, and `memcpy`. It also touches `ompt_enabled.enabled`, so OMPD activation is coupled to OMPT state.

## Integration points
Debuggers can locate exported offset/size/bitfield symbols and stop at marker functions. OMPT-specific code calls OMPD breakpoint markers around lightweight task team and task events when `ompd_state & OMPD_ENABLE_BP` is set. `ompd_dll_locations` tells the debugger where to find the companion OMPD library.

## Risks
The offset calculation uses null-pointer member address idioms and bitfield writes into integer storage; these are conventional for debugger metadata but compiler-sensitive. `ompd_init()` allocates `libname` and the location array without visible cleanup. Unix-specific `dladdr` path rewriting assumes a `libomp` to `libompd.so` sibling layout.

## Test/build signals
OMPD-enabled builds should export the generated metadata symbols and compile the breakpoint markers. Runtime checks can set `OMP_DEBUG=enabled` and verify `ompd_state` gains `OMPD_ENABLE_BP` and `ompt_enabled.enabled` becomes true. Debugger integration tests should validate layout metadata against actual runtime structs.
