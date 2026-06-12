# Research: sources/valgrind/none/tests/ppc32/test_fx.c

## Purpose

`test_fx.c` is a small PowerPC floating-point instruction test for square-root instructions. It compares behavior of `fsqrt` and `fsqrts` across zero, infinities, NaNs, negative values, tiny positives, and large positives.

Unlike the DFP files, there is no feature macro fallback in this source. It assumes the target assembler and runtime support the tested floating-point instructions.

## Important APIs/Data Structures

`do_fsqrt(double x)` and `do_fsqrts(double x)` are the instruction wrappers. Each stores the input in a two-element stack array, uses inline assembly to load the value into `fr1`, executes the instruction, stores the result into the second array slot, and returns it.

`do_one()` is the shared printer/driver. It accepts an instruction name, a function pointer, an argument array, argument count, and printf formats for input and result.

The only test data structure is the dynamically allocated `double *args` array in `main()`, populated with 19 representative values.

## Control Flow

`main()` allocates the argument array, populates edge and normal floating-point values, calls `do_one()` for `fsqrt`, calls `do_one()` for `fsqrts`, frees the array, and exits.

Each `do_one()` invocation prints a blank line and then one line per input in the form `<name> <arg> -> <result>`. `fsqrt` uses a higher precision result format (`%20.14e`), while `fsqrts` uses `%e`.

## Dependencies

The file includes `stdio.h` and `stdlib.h`. It depends on GCC-style PowerPC inline assembly, the `lfd`, `stfd`, `fsqrt`, and `fsqrts` mnemonics, and the `fr1` clobber name.

## Integration Points

This is a standalone Valgrind none-test executable. Its integration contract is stdout: expected-output comparison can observe how Valgrind emulates or passes through the two square-root instructions.

The wrapper pattern is simple and reusable for additional one-input floating-point instructions: load from `block[0]`, execute with `fr1`, store to `block[1]`, and print through `do_one()`.

## Risks

The code allocates `args` without checking for `malloc` failure. In the test environment the allocation is tiny, but it is still a C-level assumption.

Floating-point NaN signs and printed formatting may vary across toolchains or hardware if not normalized by the test harness. `fsqrts` is a single-precision-result instruction stored back through a double slot, so exact textual precision is intentionally lower than `fsqrt`.

## Test/Build Signals

A successful run prints two result blocks: one for `fsqrt` and one for `fsqrts`, each with 19 input cases. Build success requires assembler recognition of both instruction mnemonics.
