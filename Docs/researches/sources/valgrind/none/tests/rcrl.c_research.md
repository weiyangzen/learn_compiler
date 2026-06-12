# Research: sources/valgrind/none/tests/rcrl.c

## Purpose
This small floating-point arithmetic test prints a deterministic double expression. It likely serves as a regression signal for generated floating-point code and output stability.

## Important APIs/data structures
The only variable is `double U`, computed from two rational divisions and an addition. Output uses `printf("x = %f\n", U)`.

## Control flow
`main()` computes `U`, prints it, and returns `0`.

## Dependencies
It depends only on the C floating-point runtime and standard I/O.

## Integration points
Within the none tests, it provides a compact check that ordinary floating-point operations and formatted output behave consistently under Valgrind.

## Risks
The output is sensitive to floating-point formatting, compiler options, and target floating-point semantics, though the expression is simple.

## Test/build signals
Success is a single `x = ...` line matching the expected output and exit `0`. Divergence suggests arithmetic, ABI, or formatted-output differences.
