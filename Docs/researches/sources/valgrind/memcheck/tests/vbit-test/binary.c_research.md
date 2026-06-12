# Research: sources/valgrind/memcheck/tests/vbit-test/binary.c

## Purpose

`binary.c` implements the V-bit propagation oracle and test generator for two-operand VEX IR operations in Memcheck's `vbit-test` program. It executes Valgrind-generated test cases, computes the expected undefinedness bits for each binary operation category, and reports discrepancies through the shared test harness.

The file focuses on binary operations whose result definedness depends on input V-bits, input values, operation semantics, vector lane layout, immediate operands, and special cases such as shifts, bitwise AND/OR, comparisons, rotates, and narrowing operations.

## Important APIs/Data Structures

- `vbits_t` represents the undefinedness mask for a value, with `num_bits` plus scalar or 128-bit storage.
- `value_t` stores the concrete input value used to decide value-dependent propagation, for example whether an AND operand is all zero or all one.
- `irop_t` describes the VEX IR operation under test, including `op`, `undef_kind`, immediate operand index/type, and operand/result type metadata.
- `test_data_t` carries the result operand and two input operands for one execution.
- `opnd_t` combines operand type, concrete value, and V-bits.
- `and_combine` computes helper terms for value-dependent AND/OR propagation.
- `check_result_for_binary` is the central oracle. It maps `op->undef_kind` to an expected `vbits_t` and calls `complain` if the actual result differs.
- `test_shift`, `test_and`, and `test_or` generate targeted case sets for shifts and value-dependent bitwise operations.
- `test_binary_op` is the public entry point used by the broader vbit-test harness.

## Control Flow

`test_binary_op` first dispatches special undefinedness kinds. Shifts go to `test_shift`, AND to `test_and`, and OR to `test_or`. Other binary operations use a generic loop: for each non-immediate operand, clear both operands' V-bits, set the second operand's concrete value to nonzero bytes to avoid divide-by-zero traps, optionally set immediate shift-like operands to one, then make each input bit undefined one at a time. Each generated case runs through `valgrind_execute_test`, then `check_result_for_binary`.

`check_result_for_binary` selects the expected result by `undef_kind`. Simple categories produce all-defined, all-undefined, left-propagated, same-width OR, or concatenated V-bits. Shift categories either make the whole result undefined when the shift amount is undefined or call the corresponding shift V-bit helper with the concrete amount. AND/OR categories combine both operands' V-bits with the other operand's concrete bit values. Comparison, arithmetic, vector element, rotate, SHA-like, narrowing, and greater-than categories delegate to specialized helpers such as `cmp_eq_ne_vbits`, `int_add_or_sub_vbits`, `undefined_vbits_BxE`, `undefined_vbits_BxE_rotate`, `undefined_vbits_Narrow256_AtoB`, and `cmp_gt_vbits`.

`test_and` and `test_or` deliberately cover both masking and propagating cases. For AND, undefinedness is masked when the other operand is zero and propagates when the other operand is one. For OR, undefinedness is masked when the other operand is one and propagates when the other operand is zero.

## Dependencies

- Standard headers: `assert.h` and `string.h`.
- Local header `vtest.h`, which supplies the harness types, V-bit helpers, VEX IR operation metadata, `valgrind_execute_test`, `complain`, `panic`, and Boolean constants.
- The implementation depends on VEX IR operation enums such as `Iop_NarrowBin64to32x4`, `Iop_QNarrowBin64Sto32Sx4`, and `Iop_QNarrowBin64Uto32Ux4`.
- It assumes helper functions in sibling sources such as `vbits.c`, `irops.c`, `util.c`, and `valgrind.c` are linked into the program by `Makefile.am`.

## Integration Points

- `test_binary_op` is called by the vbit-test driver for operations categorized as binary in the operation table.
- `valgrind_execute_test` is the integration point with the generated executable/test mechanism that obtains Memcheck's actual V-bit result.
- `complain` reports mismatches using the operation metadata and computed expected V-bits.
- The source is part of the shared `SOURCES` list for both `vbit-test` and `vbit-test-sec`, so it supports both primary and secondary Valgrind platform builds.

## Risks

- The oracle must match Memcheck's semantics exactly; a mistake in `check_result_for_binary` can either hide a Memcheck regression or report a false failure.
- Value-dependent cases are subtle. AND/OR propagation depends on concrete values as well as V-bits, and comparisons/arithmetic depend on carry, equality, lane width, signedness, and saturation/narrowing behavior.
- Immediate operands are special-cased. Iterating V-bits for an immediate field would be invalid, while choosing unsafe immediate values could cause traps or nonsensical expectations.
- Vector lane helpers require correct element width/count combinations. A mismatch can produce plausible but wrong expected masks.
- The `UNDEF_8x16_ROTATE` case calls `undefined_vbits_BxE_rotate(16, 8, ...)`, which may be intentional reuse or a suspicious width/count pairing that deserves care if this area changes.

## Test/Build Signals

- A successful test run returns the number of generated binary-operation cases and emits no `complain` diagnostics.
- Assertion failures indicate invalid operation metadata, mismatched operand/result widths, or unsupported bit widths.
- Panic paths signal an unknown `undef_kind`, unsupported scalar size, or unexpected operation under a narrowing category.
- Build success depends on the full vbit-test target linking this file with the local V-bit, operation-table, utility, and Valgrind execution support sources.
