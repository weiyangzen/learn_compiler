# Research: sources/newlib-cygwin/newlib/libm/test/math.c

## Purpose

`math.c` is the shared vector-test harness for Newlib libm functions. It converts encoded vector rows into floating-point arguments, calls the requested math function through a signature descriptor, checks the result against precomputed expectations, and aggregates many `test_*` vector wrappers into `test_math()`.

It also contains support for regenerating vector rows when run in vector-output mode, plus disabled fallback definitions for systems without float-specific libm entry points.

## Important APIs/Data Structures

- Global state includes `merror`, `mretval`, `traperror`, `mname`, and `calc`, which control error bookkeeping and vector regeneration behavior.
- `translate_to(FILE *file, double r)` prints a double as high/low hexadecimal words using `__ieee_double_shape_type`.
- `ffcheck(double is, one_line_type *p, char *name, int serrno, int merror)` reconstructs the expected result from `p->qs[0]`, computes `mag_of_error`, increments `inacc` on insufficient precision, and prints diagnostics.
- `thedouble(long msw, long lsw)` reconstructs a double from two words.
- `frontline(...)` emits a vector row, preserving or recalculating the error-bit field depending on `reduce` and `calc`.
- `finish(...)` centralizes result checking and optional row emission.
- `run_vector_1(...)` is the main runner for one- and two-argument vector tables with descriptors `"dd"`, `"ff"`, `"ddd"`, `"fff"`, `"did"`, and `"fif"`.
- `test_math(void)` calls the individual vector wrappers for many libm functions.

## Control Flow

`run_vector_1` optionally opens a vector-output file with `VECOPEN`. In `redo` mode, it emits seed rows for several argument ranges and returns. Otherwise it calls `newfunc(name)`, then loops while `p->line` is nonzero.

For each row, it decodes `arg1` and `arg2`, resets error state, records the source line with `line(p->line)`, sets `errno` to `123`, chooses a call path based on the signature string, invokes the target function pointer, and sends the result to `finish`. `finish` calls `ffcheck`, and in vector-output mode `frontline` writes the updated row. After the loop, vector-output mode closes the file with `VECCLOSE`.

`test_math()` is straight-line orchestration: it calls each generated `test_*` wrapper with mode `0`, including the listed `log`, `logf`, `log2f`, `sin`, `sinf`, `sinh`, and `sinhf` wrappers.

## Dependencies

- Local dependency: `test.h`, which provides `one_line_type`, macros such as `VECOPEN`/`VECCLOSE`, and shared counters/helpers such as `mag_of_error`, `newfunc`, `line`, `reduce`, `redo`, and `inacc`.
- Library headers: `<math.h>`, `<ieeefp.h>`, `<float.h>`, `<errno.h>`, and `<stdio.h>`.
- Generated vector files provide the function-specific wrappers that `test_math()` calls.
- The harness depends on Newlib/libm symbols matching the descriptor strings used by each vector file.

## Integration Points

- `run_vector_1` is the primary integration point for all `*_vec.c` files in this harness family.
- `test_math()` integrates dozens of per-function wrappers into one aggregate test entry point.
- The descriptor strings used by vector files define the ABI contract between data tables and function calls.
- `ffcheck` integrates with global test accounting by incrementing `inacc` and printing function/line-specific diagnostics.
- Vector regeneration mode integrates with the same data format by writing rows through `frontline`.

## Risks

- Function pointers are passed as `char *` and cast back to typed function pointers based on string descriptors. A descriptor mismatch can cause undefined behavior.
- The code uses legacy K&R-style function definitions without explicit return types in several places, which is risky under modern compiler modes.
- The `errno` and `matherr` checks inside `ffcheck` are disabled with `#if 0`, so metadata for expected error states is not actively enforced by that block.
- Float paths skip rows only by checking `arg1 < FLT_MAX` and, for two-argument cases, `arg2 < FLT_MAX`; negative overflow bounds and NaN handling are not explicit in the visible branch.
- Raw word reconstruction depends on `__ieee_double_shape_type` layout and endianness assumptions.
- `test_math()` calls `test_y1f(0)` twice and does not visibly call a double `test_yn(0)` in the listed tail, which may be intentional legacy behavior or a coverage gap.

## Test/Build Signals

- The file has 444 lines and defines the shared `run_vector_1` runner plus the aggregate `test_math()` entry point.
- Listed vector wrappers are integrated at lines that call `test_log(0)`, `test_log2f(0)`, `test_logf(0)`, `test_sin(0)`, `test_sinf(0)`, `test_sinh(0)`, and `test_sinhf(0)`.
- Runtime failures print messages such as inaccurate answer diagnostics with function name, vector line, expected bits, observed bits, and numeric values.
- Successful build requires declarations for all `test_*` wrappers called by `test_math()` and support definitions from `test.h`.
