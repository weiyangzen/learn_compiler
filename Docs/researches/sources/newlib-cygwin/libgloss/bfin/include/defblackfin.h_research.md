# Research: sources/newlib-cygwin/libgloss/bfin/include/defblackfin.h

## Purpose

`defblackfin.h` defines assembly-oriented system-register bits, core MMR addresses, and cache/CPLB/timer/event masks for ADSP-BF535-style Blackfin cores, while retaining limited conditional support for LP Blackfin status-bit naming. It is a compatibility register-definition header for low-level runtime and assembly code.

## Important APIs/Data Structures

- `MK_BMSK_(x)` constructs bit masks from bit positions, with an unsigned long variant under `_MISRA_RULES`.
- ASTAT macros define condition, quotient, rounding, carry, overflow, and sticky overflow bits. The ASTAT layout differs when `__ADSPLPBLACKFIN__` is set.
- SEQSTAT macros expose exception-cause, operating-mode, idle-request, software-reset, and hardware-error cause fields.
- SYSCFG macros expose supervisor single-step, cycle-counter enable, and self-nesting interrupt enable, including typo-compatible aliases `SYSCFG_SSSSTEP` and `SYSCFG_CCCEN`.
- MMR address macros cover SRAM/cache controls, DCPLB/ICPLB arrays, I/D test registers, event vector entries, interrupt status/mask/latch registers, core timer registers, debug/emulation, trace buffer, watchpoint, and performance-monitor registers.
- DMEM/IMEM, TCNTL, and CPLB masks encode cache/SRAM mode, CPLB enablement, timer behavior, page sizes, access permissions, cacheability, write-through behavior, and dirty/lock/valid state.
- Deprecated ASTAT aliases at the end preserve older non-LP macro names.

## Control Flow

The file is entirely preprocessor driven. Include guards prevent duplicate definitions, `_MISRA_RULES` controls diagnostic pragmas and mask types, `__ADSPLPBLACKFIN__` triggers a warning and switches parts of the ASTAT model, and the final compatibility block emits older ASTAT aliases only for non-LP builds.

## Dependencies

The header depends on compiler/target macros rather than included files: `_MISRA_RULES` for diagnostics, `__ADSPLPBLACKFIN__` for variant selection, and the surrounding toolchain for interpreting raw MMR addresses. It has no runtime dependencies.

## Integration Points

Consumers use this header when assembling or compiling BF535-compatible low-level code that directly configures cache, CPLB, interrupt vectors, event masks, timers, watchpoints, and performance counters. It also overlaps semantically with `exception.h`, where exception decoding references the same SEQSTAT and fault-register concepts.

## Risks

The header warns if used for LP Blackfin, but still contains LP-conditional definitions; this can hide target-selection mistakes. Raw address and bit definitions have no type checking. Deprecated aliases may keep legacy code compiling while obscuring which ASTAT bit layout is intended. Any incorrect value in code using these macros can affect exception handling, cache/MMU behavior, and interrupt delivery.

## Test/Build Signals

Build validation should compile representative BF535-compatible assembly and C preprocessing units that reference ASTAT, SEQSTAT, event, DMEM/IMEM, timer, and CPLB macros. A useful negative signal is the explicit preprocessor warning when `__ADSPLPBLACKFIN__` selects this header. `_MISRA_RULES` builds should also verify pragma push/pop balance and unsigned mask expressions.
