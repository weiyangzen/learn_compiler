# Research: sources/llvm-project/openmp/runtime/src/ompd-specific.h

## Purpose
This header declares OMPD support state and enumerates the libomp data structure layout metadata that `ompd-specific.cpp` exports. It is the contract between the runtime and OpenMP debugger support.

## Important APIs/data structures
The public declarations under `OMPD_SUPPORT` include `ompd_init()`, `ompd_env_block`, `ompd_env_block_size`, `__kmp_tool_verbose_init`, `ompd_state`, and `OMPD_ENABLE_BP`. The major macro lists are `OMPD_FOREACH_ACCESS`, `OMPD_FOREACH_BITFIELD`, and `OMPD_FOREACH_SIZEOF`, covering fields in `kmp_info_t`, `kmp_team_t`, task structures, OMPT structures, ICVs, and global runtime variables.

## Control flow
This header has no runtime control flow. It uses macro lists to let implementation code generate declarations and initialization logic consistently for offsets, bitfields, and sizes.

## Dependencies
It includes `kmp.h`, `omp-tools.h`, and `<stdint.h>`. The listed types and globals must exist in the included runtime headers. The declarations are present only when `OMPD_SUPPORT` is enabled.

## Integration points
`ompd-specific.cpp` consumes the macro lists to define and initialize metadata globals. OMPT and wait/release code can inspect `ompd_state` and call breakpoint functions declared elsewhere through the OMPD support surface.

## Risks
The macro lists must be kept synchronized with runtime structure changes; stale fields cause compile failures, while missing fields can break debugger inspection. Since these lists expose internal layout details, refactoring core structs has OMPD compatibility implications.

## Test/build signals
An OMPD-enabled build is the primary signal because every listed field/type must compile. Debugger tests should compare exported offsets and sizes with the runtime's actual ABI. Non-OMPD builds should exclude these declarations cleanly.
