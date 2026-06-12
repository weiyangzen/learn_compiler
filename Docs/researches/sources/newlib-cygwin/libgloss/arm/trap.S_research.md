# Research: sources/newlib-cygwin/libgloss/arm/trap.S

## Purpose
This file provides legacy ARM runtime stack-overflow trap entry points for non-EABI builds.

## Important APIs/Data Structures
It exports `__rt_stkovf_split_small` and `__rt_stkovf_split_big`. The code uses ARM PCS registers `sp`, `sl`, `ip`, `lr`, and `fp` to reason about stack overflow and stack extension requirements.

## Control Flow
`__rt_stkovf_split_small` copies `sp` to `ip` and falls through to the big handler. `__rt_stkovf_split_big` computes the extra stack requirement with `SUB ip, sp, ip`, but no dynamic stack extension is implemented. It terminates by issuing `SWI_Exit`.

## Dependencies
It includes `arm.h` and, for non-EABI builds, `swi.h`. The whole implementation is disabled under `__ARM_EABI__`.

## Integration Points
This supports compiler-emitted software stack checking in old APCS/non-EABI configurations. It assumes the runtime sets `sl` with a guard area, as done by ARM startup code.

## Risks
The handler does not recover or allocate a new stack chunk; it exits. If accidentally linked into code expecting true split-stack growth, overflow handling will be termination-only. It is not available for EABI.

## Test/Build Signals
Build checks should confirm symbols appear only in non-EABI configurations. A stack-checking test can force overflow and verify the monitor exit path is reached.
