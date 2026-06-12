# Research: sources/valgrind/none/tests/ppc64/test_isa_2_07_part2.c

## Purpose

This file is a standalone Valgrind none-test program for PowerPC ISA 2.07 VSX instructions. It is compiled only when `HAS_ISA_2_07` is defined; otherwise `main` prints `NO ISA 2.07 SUPPORT` and exits successfully. The tested surface is centered on scalar single-precision VSX operations, VSX conversions, VSX logical operations, and VSX scalar load/store variants that are sensitive to floating-point bit patterns and endian lane placement.

The program prints deterministic input/result lines rather than making ordinary C assertions. In the Valgrind test suite, those lines become the observable signal used by expected-output comparison. It is therefore both an instruction coverage driver and an output normalizer for cases where native hardware and VEX emulation can disagree in unimportant low bits.

## Important APIs and Data Structures

- `HWord_t` abstracts the host GPR word size and backs the fixed register globals `r14` and `r15`, which are bound to PowerPC registers for inline assembly operands.
- `r14`, `r15`, `r16`, `r17`, `f14`, `f15`, `f16`, and `f17` reserve architectural registers for direct instruction setup and result capture.
- CR/XER/FPSCR helper macros such as `SET_CR`, `SET_XER`, `GET_CR`, `GET_XER`, and `SET_FPSCR_ZERO` manipulate processor state around test instructions.
- `build_special_fargs_table()` allocates and populates `spec_fargs` and `spec_sp_fargs` with 20 double/single values, including finite numbers, zeros, infinities, signaling NaNs, quiet NaNs, and denormals.
- `fp_test_args_t` stores indexes into the special floating-point tables for binary operand combinations.
- `vx_fp_test_basic_t`, `vx_fp_test2_t`, `ldst_test_t`, `xs_conv_test_t`, and `logic_test_t` describe instruction functions, names, precision/result conventions, operand lists, load/store base data, and logical op metadata.
- `vec_out`, `vec_inA`, and `vec_inB` are global Altivec/VSX vectors used as the inline assembly input and output registers.
- `vx_fp_tests`, `vsx_one_fp_arg_tests`, `vx_simple_scalar_fp_tests`, `ldst_tests`, `xs_conv_tests`, `logic_tests`, and `all_tests` are sentinel-terminated dispatch tables.
- `check_reciprocal_estimate()` is a semantic validator for reciprocal estimate instructions. It accepts exact results, mathematically close estimates, or masked-bit agreement when theoretical tolerance computation is not normal.

## Control Flow

`main` iterates over `all_tests`, prints each category name, and invokes the category function. There is no command-line selection in this file.

`test_vx_fp_ops()` drives multiply-add/subtract, negative multiply-add/subtract, multiply, and divide scalar single-precision variants. It builds the special argument table, chooses vector element addresses based on `isLE`, loads operand doublewords into `vec_inA`, `vec_inB`, and sometimes `vec_out`, executes the selected inline assembly wrapper, and prints hexadecimal source/result words. For `xsmadd*`, `xsmsub*`, `xsnmadd*`, and `xsnmsub*`, it uses `do_asp` and a `goto again` path to run both `asp` and `msp` forms from the same table entry.

`test_vsx_one_fp_arg()` runs one-input conversion, round, square-root, reciprocal, and reciprocal-square-root tests. It selects source and destination lanes according to precision and endian mode, clears `vec_out`, executes the wrapper, and prints either a raw result or a `PASS`/`FAIL` result from `check_reciprocal_estimate()`.

`test_vsx_two_fp_arg()` covers two-input scalar single operations such as `xsaddsp` and `xssubsp`, loading one doubleword per input vector and printing the selected result doubleword.

`test_ldst()` dispatches each `ldst_test_t` entry to `_do_store_test()` or `_do_load_test()`. Store tests initialize target memory, copy a source value into the appropriate vector lane, execute the store instruction, and print the stored word. Load tests either load integer words from `viargs` or single-precision values from `spec_sp_fargs`, then print the resulting doubleword in `vec_out`.

`test_xs_conv_ops()` tests scalar signed/unsigned integer-to-single conversion using `vdargs`; `test_vsx_logic()` runs `xxleqv`, `xxlorc`, and `xxlnand` over aligned integer vector data.

## Dependencies

The file depends on PowerPC compiler support for register variables, `-mregnames`, Altivec/VSX vector types, and inline assembly constraints such as `wa`, `b`, `r`, and `f`. It includes standard C headers for memory, math, allocation, and integer types: `stdio.h`, `stdint.h`, `stdlib.h`, `string.h`, `malloc.h`, `altivec.h`, and `math.h`.

Runtime behavior depends on the compile-time macros `HAS_ISA_2_07` and `VGP_ppc64le_linux`. `HAS_ISA_2_07` gates the entire real test body, while `VGP_ppc64le_linux` controls VSX lane offsets for little-endian output consistency.

## Integration Points

This program integrates with Valgrind's PowerPC none-test infrastructure as a generated-output ISA exerciser. The source path and `HAS_ISA_2_07` macro imply that the surrounding make/check machinery decides whether the test is compiled for a capable target. The emitted lines are the contract with the `.stdout.exp` style expected outputs commonly used by Valgrind tests.

The tested instructions are direct inputs to Valgrind/VEX instruction decoding and emulation coverage. The special floating-point argument table intentionally covers NaN, infinity, zero, denormal, and normal cases so regressions in FPSCR behavior, scalar lane placement, or conversion semantics become visible in output diffs.

## Risks

- The code relies on exact register allocation through global register variables; compiler option drift can break assumptions before runtime.
- Endian-sensitive pointer arithmetic on vector objects is manually maintained. Any change to `isLE` handling risks comparing or printing the wrong half of a VSX register.
- `build_special_fargs_table()` allocates memory and never frees it, which is acceptable for this short process but would be unsuitable as reusable library code.
- Reciprocal estimate validation deliberately accepts tolerance ranges rather than exact bit patterns; this reduces false failures but can hide low-bit emulation changes.
- The file uses pointer casts between floating-point, integer, and vector storage. These are typical for architecture tests but are sensitive to compiler aliasing and optimization behavior.
- Some test names are built in a fixed 20-byte `malloc` buffer; current names fit, but future longer names could overflow unless the buffer size is revisited.

## Test/Build Signals

The header comments and code imply a PowerPC 64-bit build with Altivec/VSX enabled. A meaningful run requires `HAS_ISA_2_07`; without it, the only signal is the `NO ISA 2.07 SUPPORT` line.

Useful build signals are successful compilation with a PowerPC compiler that supports the inline assembly mnemonics and no unexpected warnings around register variables or vector pointer arithmetic. Useful runtime signals are stable category headers, deterministic hexadecimal result lines, and `PASS` rather than `FAIL` for reciprocal estimate checks. Under Valgrind, expected-output diffs are the primary regression indicator.
