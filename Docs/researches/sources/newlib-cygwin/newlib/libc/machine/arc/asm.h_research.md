# Research: sources/newlib-cygwin/newlib/libc/machine/arc/asm.h

## Purpose
defines shared ARC assembler compatibility macros for entry points, function metadata, branch forms, and architecture feature flags.

## Important APIs/Data Structures
Macros observed: `ARC_NEWLIB_ASM_H`, `ENDFUNC`, `ENDFUNC0`, `ENTRY`, `FUNC`, `_ENTRY`, `__ARCEM__`, `__ARCHS__`, `__ARC_BARREL_SHIFTER__`, `__ARC_LL64__`, `add_l`, `b_l`, `bcc_l`, `bcc_s`, `bclr_l`, `beq_l`, `bic_l`, `bne_l`, and 12 more. These macros abstract ARC ISA differences for the listed memory/string assembly routines.

## Control Flow
Compile-time feature checks choose ARC EM/HS behavior, long versus short branch mnemonics, barrel-shifter helpers, and symbol/function annotations.

## Dependencies
Included by ARC `.S` files and dependent on the ARC assembler accepting the selected instruction aliases and metadata directives.

## Integration Points
This header is the common ABI and portability layer for ARC `memcmp` and `memcpy` variants in this work item.

## Risks
Macro changes can affect every ARC assembly symbol, causing incorrect branches, missing function sizes, or use of instructions unavailable on a configured core.

## Test/Build Signals
Signals are ARC target assembly builds across ARC EM/HS and barrel-shifter configurations, plus disassembly checks for expected entry symbols.
