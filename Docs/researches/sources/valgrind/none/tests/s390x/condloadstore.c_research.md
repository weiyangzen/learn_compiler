# Research: sources/valgrind/none/tests/s390x/condloadstore.c

## Purpose
This file tests s390x conditional load and store instructions across every condition mask and condition-code value. It covers `LOC`, `LOCG`, `LOCR`, `LOCGR`, `STOC`, and `STOCG`.

## Important APIs/Data Structures
The main interfaces are macro families `LOAD_REG_MEM`, `LOAD_REG_REG`, and `STORE_REG_REG`. They set up fixed registers, synthesize a selected condition code with `alr`, execute an instruction macro from `opcodes.h`, and print the final target value. Higher-level macros `INSNVALCCINIT`, `INSNVALCC`, `INSNVAL`, and `DO_INSN` sweep masks, initial values, source values, and condition codes.

## Control Flow
`main()` invokes `DO_INSN` for each instruction family. For every source value, initial target value, condition code, and mask, the generated inline assembly determines whether the target should change. Output lines record the source, initial value, mask, condition code, and final value.

## Dependencies
It depends on `<stdio.h>`, `<stdlib.h>`, and `opcodes.h`. The opcodes are emitted through macros such as `LOC`, `LOCG`, and `STOCG`, so s390x assembler support is required.

## Integration Points
The test checks Valgrind's handling of condition-code-dependent memory/register effects, including whether stores leave memory untouched when the mask excludes the current `cc`.

## Risks
The test relies on manually selected `alr` operands to produce condition codes 0 through 3. Any compiler register allocation conflict with fixed registers 1, 2, or 5 would corrupt coverage. The macro expansion is large and stdout-sensitive.

## Test/Build Signals
Build success confirms the conditional instruction macros are available. Runtime output should show unchanged targets for excluded masks and replaced targets for included masks across all generated cases.
