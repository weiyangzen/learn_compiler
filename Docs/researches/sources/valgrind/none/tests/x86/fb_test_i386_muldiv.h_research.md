# Research: sources/valgrind/none/tests/x86/fb_test_i386_muldiv.h

## Purpose
This header is a macro template for multiply and divide instruction tests in `fb_test_i386.c`. It generates byte, word, and long helpers for instructions selected through the `OP` macro.

## Important APIs/Data Structures
The generated APIs are `test_OPb`, `test_OPw`, and `test_OPl` through `glue`. Each helper receives input halves or operands, executes the configured instruction, captures result registers and flags, and prints through `xxprintf`.

## Control Flow
The byte helper places the dividend in `eax`, executes `OPb` with an 8-bit operand, captures `eax` and flags, and prints. The word and long helpers also seed `edx` as the high half, execute the instruction, capture both `edx` and `eax`, and print high/low result words plus condition codes.

## Dependencies
This header depends on an including file that defines `OP`, `glue`, `stringify`, `CC_MASK`, and `xxprintf`. It uses GCC inline assembly with fixed `eax` and `edx` constraints because x86 multiply and divide instructions use implicit accumulator registers.

## Integration Points
`fb_test_i386.c` includes this header for `div` and `idiv` test generation, and nearby code also covers related multiply forms. The header contributes to the parent CPU-semantics digest.

## Risks
Divide instructions can fault on divide-by-zero or quotient overflow, so the including test harness must supply safe operands. The helpers set initial flags to zero, but many multiply/divide flags are undefined or partially defined; the chosen `CC_MASK` must reflect what the test intends to compare.

## Test/Build Signals
Successful integration is a clean `fb_test_i386` build and stable digest output. Build failures point to missing macros or invalid inline assembly constraints; runtime faults usually mean an unsafe operand set or incorrect emulation of implicit-register divide semantics.
