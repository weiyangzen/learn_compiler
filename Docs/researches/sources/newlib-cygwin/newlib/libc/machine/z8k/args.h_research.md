# Research: sources/newlib-cygwin/newlib/libc/machine/z8k/args.h

## Purpose
`args.h` centralizes Z8000 argument-register aliases for segmented Z8001 and unsegmented Z8002-style builds.

## Important APIs/data structures
For `__Z8001__`, it emits `segm` and defines `PARG_0` as `rr6`; otherwise it emits `unsegm` and defines `PARG_0` as `r7`. It also defines common aliases `LARG_0`, `ARG_0`, and `LARG_1` for long and normal argument registers.

## Control flow
The only control flow is compile-time selection on `__Z8001__`. The selected assembler mode and aliases shape how assembly routines refer to incoming pointer and scalar arguments.

## Dependencies
The file assumes Z8000 assembler directives `segm` and `unsegm` and Z8000 register names. It has no include guard, so it is meant to be included in controlled assembly contexts.

## Integration points
Although the listed Z8K assembly files mostly encode their register usage directly, this header is the local convention source for any Z8K routine that wants symbolic argument names across segmented and unsegmented modes.

## Risks
Wrong aliases produce ABI-incompatible argument access. Including the header in a context that has already selected a conflicting assembler mode could cause assembler errors or subtle addressing mistakes.

## Test/build signals
Build checks should assemble any includers in both `__Z8001__` and non-`__Z8001__` modes. ABI smoke tests should confirm pointer arguments arrive in the expected register pairs or registers for segmented and unsegmented targets.
