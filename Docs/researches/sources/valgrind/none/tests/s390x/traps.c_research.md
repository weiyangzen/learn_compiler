# Research: sources/valgrind/none/tests/s390x/traps.c

## Purpose
Exercises s390x trapping arithmetic/compare instruction forms and verifies SIGFPE delivery behavior for conditional trap masks. It covers load-and-trap, compare-register-and-trap, compare-immediate-and-trap, and logical compare-and-trap variants.

## Important APIs/Data Structures
Defines mask constants such as `MSK_GT`, `MSK_LT`, `MSK_EQ`, and `MSK_ALWAYS`, plus `msk_op` labels. `handle_sigfpe()` reports signal data. Macro families generate instruction invocations using raw opcodes and expected trap masks for signed and unsigned cases.

## Control Flow
`main()` installs the SIGFPE handler, then expands the test macros over operand values and trap masks. Each generated instruction either continues or triggers the handler depending on comparison outcome.

## Dependencies
Depends on signal, FPU, ucontext, stdio, stdlib, and unistd headers plus s390x raw instruction encodings. It does not use local helper headers.

## Integration Points
Covers Valgrind's s390x trap-instruction decode, condition evaluation, and synchronous signal delivery path.

## Risks
Trap tests are sensitive to exact signal code and continuation behavior. Raw opcode fields and macro expansion make maintenance difficult, and host support for trapping instruction variants is required.

## Test/Build Signals
Passing output is the expected sequence of trap/no-trap reports from the harness. Build or runtime failures usually indicate unsupported opcodes, bad trap mask evaluation, or signal-frame issues.
