# Research: sources/valgrind/memcheck/tests/vcpu_fnfns.c

## Purpose

`vcpu_fnfns.c` checks that common floating-point library functions execute predictably under Valgrind. It prints deterministic samples for double and float variants across representative input ranges.

## Important APIs/Data Structures

The single `main()` function exercises `floor`, `ceil`, `sin`, `cos`, `tan`, `exp`, `sqrt`, `log`, `log10`, `asin`, `acos`, `atan`, and `atan2` plus their float forms. Local variables `d`, `f`, `i`, `tinyD`, and `tinyF` control repeatable stepping.

## Control Flow

The program runs a series of loops over fixed ranges: broad `-2..2` inputs for many functions, nonnegative inputs for root/log functions, and `-1..1` inputs for inverse trig. Each loop prints the input and result using stable formats designed to reduce cross-platform noise.

## Dependencies

It depends on `<math.h>` and `<stdio.h>`, and on libm availability during linking. It has no project-local dependencies.

## Integration Points

The test belongs to Memcheck's vcpu-style regression set and helps expose translation or shadow-state problems in common floating-point function paths. Expected-output files outside this work item normally compare the printed stream.

## Risks

Results can vary across libm implementations, architectures, or rounding modes despite the formatting kludges. Near-boundary values for log and inverse trig may produce infinities or precision differences. It is a print-comparison test rather than an assertion-based unit test.

## Test/Build Signals

Build success requires linking the math library where needed. Runtime success is deterministic stdout matching the expected file, with no Memcheck complaints about the function calls.
