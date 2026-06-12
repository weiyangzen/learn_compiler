# Research: sources/valgrind/memcheck/tests/sigaltstack.c

## Purpose
`sources/valgrind/memcheck/tests/sigaltstack.c` is a focused Valgrind Memcheck test artifact for alternate signal stack delivery test. It belongs to the listed subset and should be understood as regression coverage rather than reusable application code.

## Important APIs/Data Structures
The important local interfaces and data structures are `stack_t`, `sigaction`, mmaped alternate stack, and `sig_handler`. These names define the test surface that Memcheck, the compiler, or the platform ABI must preserve for the expected diagnostics to remain meaningful.

## Control Flow
The control flow maps an executable alternate stack, registers it with `sigaltstack`, raises `SIGUSR1`, and prints the handler local address. The file keeps the scenario compact so that a failure usually points at the relevant Memcheck wrapper, instruction semantic, signal path, or build rule.

## Dependencies
The file depends on the C/POSIX headers included by the source and the Memcheck test harness that builds and runs it with expected stdout or stderr comparisons.

## Integration Points
The integration point is Memcheck's runtime checking for the specific libc, syscall, signal, allocation, string, or shadow-memory behavior driven by the test.

## Risks
Risk is mainly platform variability and intentional undefined or invalid behavior used as the test stimulus. Changes to libc, kernel behavior, optimization, or expected-output filters can alter observable results.

## Test/Build Signals
Useful signals are successful compilation, the expected process exit status, and stdout/stderr matching the Memcheck `.vgtest` expectations without extra unexpected errors.
