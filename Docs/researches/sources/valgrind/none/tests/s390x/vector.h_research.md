# Research: sources/valgrind/none/tests/s390x/vector.h

## Purpose
Defines the reusable s390x vector-test harness used by multiple vector instruction test files. It supplies the 128-bit operand type, deterministic pseudo-random data generation, printing controls, and the macro that generates instruction-specific test functions.

## Important APIs/Data Structures
`V128` is a union exposing the same 16 bytes as signed/unsigned integer lanes, float lanes, double lanes, and 128-bit integer lanes. `s390x_test_usageInfo` flags select which operands/results to print. `struct insn_operands` groups vector and scalar inputs/results. `s390_test_generate()` creates `test_<insn>_selective()` and `test_<insn>()` around an inline asm template.

## Control Flow
Generated tests randomize scalar and vector operands, load them into vector registers v1..v3, initialize v5, run the supplied instruction string, store registers back, then print changed or requested fields. `test()` macros repeat generated tests `S390_TEST_COUNT` times.

## Dependencies
Depends on standard C headers `stdbool.h`, `stdint.h`, `stdio.h`, and `string.h`, plus GCC vector/inline-asm support and s390x vector registers.

## Integration Points
This header is the integration backbone for `vector.c`, `vector_float.c`, `vector_integer.c`, and `vector_string.c`. It standardizes output format so expected files can compare only the fields relevant to each instruction class.

## Risks
Because the header defines functions and globals, it is intended for direct inclusion into one translation unit at a time, not shared linking. Random data is deterministic but stateful; adding tests can shift later outputs. Inline asm register and memory constraints must stay synchronized with generated operand names.

## Test/Build Signals
Build success confirms compiler support for 128-bit types, vector registers, and the listed asm constraints. Passing tests produce stable `insn <name>:` blocks with selected operand/result lines.
