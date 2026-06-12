# Research: sources/valgrind/none/tests/ppc64/test_dfp4.c

## Purpose
`test_dfp4.c` tests DFP classification, data-group, and exponent-test instructions. It focuses on CR-result-producing DFP predicates rather than arithmetic results, covering both 64-bit and 128-bit DFP values.

## Important APIs/data structures
`dfp_val_t` is an endian-sensitive union that can hold `_Decimal64`, `_Decimal128`, a raw 64-bit word, or two 64-bit words. Instruction wrappers include `_test_dtstdc`, `_test_dtstdcq`, `_test_dtstdg`, `_test_dtstdgq`, `_test_dtstex`, and `_test_dtstexq`. The classification/group wrappers accept BF and a data-class/group selector, then map that selector to immediate masks `1`, `2`, `4`, `8`, `16`, and `32`.

The file defines DFP operand tables, pair-index table `dfp_2args_x1`, descriptor enums and structs, `dfp_ClassAndGroupTest_tests`, and `dfp_ExpTest_tests`.

## Control flow
`test_dfp_ClassAndGroupTest_ops` iterates over class/group instruction descriptors and every DFP test value. For each value it repeats with BF 0 and BF 5, loops through six class/group immediates, clears FPSCR/CR/XER, calls the wrapper by passing operand addresses, reads CR, extracts the selected field, and prints the input plus CR result.

`test_dfp_ExpTest_ops` iterates over exponent-test descriptors and operand pairs. It repeats with BF 4 and BF 7, clears state, calls `dtstex` or `dtstexq`, extracts the selected CR field, and prints both operands and the result. `main` runs exponent tests first, then class/group tests, under `HAS_DFP`.

## Dependencies
The source depends on DFP C types, ppc DFP assembler support, GNU inline assembly, and endian macros for 128-bit raw layout. Comments call out GCC 5-era ABI alignment differences for 128-bit arguments; wrappers pass operand pointers to avoid compiler notes and alignment ambiguity.

## Integration points
This test complements the arithmetic/conversion DFP files by validating predicate instructions and condition-register writes. Expected output checks selected BF placements and class/group masks across finite values, zeros, NaNs, infinities, and paired exponent cases.

## Risks
The DCM/DGM fields are really masks; the harness only tests one bit at a time, so it does not cover multi-bit mask combinations. BF coverage is intentionally partial. The pointer-passing pattern is important for ABI stability; changing wrappers to pass 128-bit values directly can reintroduce compiler ABI-note noise or different calling conventions.

## Test/build signals
Unsupported builds print `HAS_DFP not detected.`. Supported runs print headings for exponent tests and class/group tests followed by CR nibbles. Build errors point to DFP type/assembler support. Runtime differences isolated to CR fields indicate predicate semantics, BF extraction, or VEX condition-register write regressions.
