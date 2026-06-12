# Research: sources/sparse/target-h8300.c

## Purpose
`target-h8300.c` defines Sparse's H8300 target descriptor and type overrides.

## Important APIs/Data Structures
It exports `target_h8300`. `init_h8300()` sets pointer-sized ctypes, size types, `wchar`, and fast integer ctypes. `predefine_h8300()` emits `__H8300H__`.

## Control Flow
Target initialization applies ctype overrides through `init_h8300()`, then preprocessing uses `predefine_h8300()`.

## Dependencies
It depends on `symbol.h`, `target.h`, and `machine.h`.

## Integration Points
The descriptor configures LP32, big-endian, and 64-bit long double behavior for target configuration.

## Risks
Manual ctype overrides are easy to desynchronize from actual ABI headers. Only the H8300H macro is emitted, so sub-architecture coverage may be limited.

## Test/Build Signals
Signals include `__H8300H__` definition, big-endian setting, and expected `size_t`, `ssize_t`, pointer, and `wchar` ctype choices.
