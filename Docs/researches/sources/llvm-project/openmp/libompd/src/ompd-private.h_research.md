# Research: sources/llvm-project/openmp/libompd/src/ompd-private.h

## Purpose
This private header collects libompd implementation-only definitions: the OMPD-visible state list mirrored from OMPT and the target primitive type enum used when interpreting debugged-process memory.

## Important APIs/Data Structures
- `FOREACH_OMPD_STATE(macro)` is the source of truth for supported OMPT/OMPD state names and numeric codes.
- `OMPD_LAST_OMP_STATE` marks the last standard state (`ompt_state_overhead`) for enumeration bounds.
- `ompd_target_prim_types_t` names target primitive representations (`char`, `short`, `int`, `long`, `long long`, pointer) plus invalid/max sentinels.

## Control Flow
The file is macro-driven. `omp-state.cpp` expands `FOREACH_OMPD_STATE` into switch cases for name lookup, while target-memory helpers can use `ompd_target_prim_types_t` to request primitive casts. There is no executable control flow in this header.

## Dependencies
It includes `ompd-types.h`, which in turn includes `omp-tools.h`. The state constants use OMPT names from `omp-tools.h`, so the private list must stay aligned with the OMPT header version used to build libompd.

## Integration Points
`omp-state.cpp` uses the state macro to implement `ompd_enumerate_states`. Target value helpers and ICV readers use the primitive enum to describe target-side integer and pointer sizes discovered from debug information.

## Risks
The state list duplicates OMPT state definitions; divergence from `omp-tools.h` would lead to wrong debugger enumeration output. `OMPD_LAST_OMP_STATE` must be updated when standard states are added, or enumeration will reject valid current states or stop too early.

## Test/Build Signals
`test_ompd_enumerate_states.c` and state-oriented GDB tests provide behavioral coverage. Compile failures would also surface if OMPT state names used here disappear or change type in `omp-tools.h`.
