# Research: sources/valgrind/none/tests/ppc32/test_dfp4.c

## Purpose

`test_dfp4.c` tests PowerPC decimal floating-point classification/group and exponent-test instructions. It covers `dtstdc`, `dtstdcq`, `dtstdg`, `dtstdgq`, `dtstex`, and `dtstexq`, verifying that instruction results are placed into selected condition-register fields for both 64-bit and 128-bit decimal inputs.

The file is compiled into meaningful tests only when `HAS_DFP` is defined.

## Important APIs/Data Structures

`dfp_val_t` is the central data union. It overlays `_Decimal64`, `_Decimal128`, a 64-bit integer representation, and a split 128-bit representation whose high/low member order changes under `VGP_ppc64le_linux`. The wrappers accept `dfp_val_t *` pointers rather than decimal values directly to avoid GCC 128-bit argument alignment diagnostics noted in the source comments.

CR/XER/FPSCR helper macros reset and inspect machine state. The instruction wrappers validate immediate fields and emit literal assembler variants for each supported data-class, data-group, or BF case.

`dfp64_vals` and `dfp128_vals` provide the shared set of decimal finite, zero, NaN, signaling-NaN, and infinity encodings. `dfp_2args_x1` defines operand pairs for exponent-test coverage. `dfp_one_arg_test_t` drives class/group tests; `dfp_test_t` drives two-operand exponent tests.

## Control Flow

`main()` walks `all_tests`, which runs exponent tests first and class/group tests second.

`test_dfp_ClassAndGroupTest_ops()` iterates `dtstdc`, `dtstdcq`, `dtstdg`, and `dtstdgq`. For every decimal input it runs data class/group mask values `0..5`, first with `BF=0` and then with `BF=5`. Before each instruction it clears FPSCR/CR/XER, invokes the pointer-based wrapper, extracts the selected CR field with `((flags >> (4 * (7-BF)))) & 0xf`, and prints the value.

`test_dfp_ExpTest_ops()` tests `dtstex` and `dtstexq` over selected input pairs. It repeats all cases for `BF=4` and `BF=7`, again resetting machine state and printing the selected CR nibble.

## Dependencies

The file uses C decimal floating types (`_Decimal64`, `_Decimal128`) and PowerPC DFP inline assembly. It depends on target endianness/ABI macros for the 128-bit union layout. Standard headers are limited to `stdio.h`, `stdlib.h`, and `stdint.h`.

## Integration Points

This file integrates with the Valgrind none-test suite by emitting compact condition-register traces for DFP predicate instructions. It shares the same raw DFP value vocabulary as the neighboring DFP tests, making output comparable across arithmetic, comparison, and classification coverage.

Instruction integration is through table rows in `dfp_ClassAndGroupTest_tests` and `dfp_ExpTest_tests`. BF coverage is intentionally limited to representative fields rather than all eight fields.

## Risks

The union layout is explicitly sensitive to little-endian PPC64, even though the path is under a ppc32 test directory. Any new target macro combination must preserve the intended high/low order for `_Decimal128`.

The wrappers test individual class/group mask bits only, not combinations, and the source comments state that combined masks are assumed to work if individual values work. That leaves a coverage gap for multi-bit DCM/DGM behavior.

The code depends on pointer-passed decimal values to avoid compiler ABI diagnostics; changing wrapper signatures back to by-value would risk build noise or ABI-sensitive behavior.

## Test/Build Signals

With `HAS_DFP`, stdout should include `Test DFP exponent test instructions` and `Test DFP class and group test instructions`, followed by raw DFP encodings and CR nibbles for the requested BF values. A non-DFP build should emit `HAS_DFP not detected.`.

Useful regression signals are stable CR nibble values for all six class/group masks and both selected exponent-test BF fields.
