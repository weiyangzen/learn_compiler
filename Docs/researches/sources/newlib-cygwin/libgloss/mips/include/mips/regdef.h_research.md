# Research: sources/newlib-cygwin/libgloss/mips/include/mips/regdef.h

## Purpose
Defines ABI-friendly symbolic names for MIPS general-purpose registers for assembly sources.

## Important APIs/Data Structures
Provides aliases such as `zero`, `AT`, `v0/v1`, `a0` through argument registers, `t*`, `s*`, `k0/k1`, `gp`, `sp`, `fp`/`s8`, and `ra`. The temporary/argument mapping depends on ABI, especially O32 versus N32/N64/EABI.

## Control Flow
The header is a macro map with ABI conditionals. It selects whether registers 8-15 are `t0`-`t7` or extended argument/temporary names based on `_MIPS_SIM`.

## Dependencies
Depends on ABI macros such as `_MIPS_SIM`, `_ABIO32`, `_ABIN32`, `_ABI64`, and `_ABIEABI`. It has no includes and no runtime code.

## Integration Points
Included by assembly files such as `uhi_getargs.S` to keep register naming readable and ABI-aware.

## Risks
Assembly assembled under the wrong ABI can use incompatible argument and temporary register names. Macro aliases can also conflict with local labels or custom definitions.

## Test/Build Signals
Assemble representative files under O32, N32, N64, and EABI configurations and inspect register allocation in generated assembly where ABI-sensitive names are used.
