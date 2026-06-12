# Research: sources/valgrind/memcheck/tests/wrap6.c

## Purpose

`wrap6.c` stress-tests Valgrind's `CALL_FN_*` wrapper macros for functions with zero through twelve word-sized arguments. It also tries to expose caller-save register preservation bugs around hidden original-function calls.

## Important APIs/Data Structures

Key macros include `TRASH_IREGS`, `LOOPS_START`, `LOOPS_END`, and many `CALL_FN_W_*` / `CALL_FN_v_*` variants. It defines `UInt fn_0()` through `fn_12()` and matching wrapper functions. `one_actual_return_value` prevents loop constant folding.

## Control Flow

Each original `fn_N` allocates a word array, stores its arguments, trashes many integer registers through `TRASH_IREGS`, frees the array, and returns a computed value. Each wrapper soaks up registers with nested loops, calls the original through the arity-specific macro, prints results, and asserts loop-register integrity on exit. `main()` invokes all arities with fixed values.

## Dependencies

The file depends on `valgrind.h`, libc allocation and I/O, assertions, compiler support for `register` variables and optional Clang `optnone`, and stable word-sized wrapper ABI behavior.

## Integration Points

It is a broad ABI regression for Valgrind function wrapping, covering both return-value and void original calls for lower arities and word argument passing up to twelve arguments.

## Risks

The test is compiler- and architecture-sensitive by design. Register allocation differences may reduce stress. A wrapper prototype mismatch, such as the zero-argument wrapper accepting a dummy argument, relies on wrapper macro conventions and could be fragile.

## Test/Build Signals

Success is completion through all `fn_0` to `fn_12` sections without assertion failures, crashes, or wrong wrapper macro behavior. Build signals include successful compilation under GCC and Clang.
