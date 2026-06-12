# Research: sources/newlib-cygwin/newlib/libc/machine/i386/i386mach.h

## Purpose
This header is the assembly portability layer used by the i386 machine assembly files.

## Important APIs/data structures
Important macros are `__USER_LABEL_PREFIX__`, `__REG_PREFIX__`, `CONCAT1/CONCAT2`, `SYM(x)`, `REG(x)`, register aliases such as `eax`, `esi`, and x87/MMX aliases, `SOTYPE_FUNCTION`, `__CLI`, and `__STI`.

## Control flow
Preprocessor control flow defines default symbol/register prefixes, builds token-pasting helpers, maps logical register names to assembler spellings, optionally emits ELF function type directives, and optionally maps interrupt-control macros to real `cli`/`sti` instructions.

## Dependencies
It depends on GNU cpp token concatenation and target-provided `__USER_LABEL_PREFIX__`. `_I386MACH_NEED_SOTYPE_FUNCTION` and `_I386MACH_DISABLE_HW_INTERRUPTS` are external configuration knobs.

## Integration points
Every listed i386 assembly routine includes this header, so it is the common integration point for ABI spelling and assembler compatibility. A change here affects all i386 machine symbols at once.

## Risks
Risks include incorrect leading underscores, register prefix mismatches between assemblers, and type directives being emitted or suppressed for the wrong object format. Interrupt macros are intentionally empty unless explicitly enabled, so users must not assume they always disable interrupts.

## Test/build signals
Build signals are successful preprocessing of each i386 `.S` file and symbol names matching the target ABI. Object dumps should show the expected public names with no stray literal macro tokens.
