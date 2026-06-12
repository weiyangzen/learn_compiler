# Research: sources/newlib-cygwin/newlib/libm/test/test.h

## Purpose

`test.h` is the shared declaration and data-layout header for the Newlib libm/libc test harness. It defines vector record structures, conversion-test record structures, tolerance constants, code-generation macros for vector files, suite prototypes, and assertion-helper prototypes.

The listed vector files depend on this header for `one_line_type` and the wrapper convention around `run_vector_1`.

## Important APIs and Data Structures

- `HAVE_FLOAT` enables float-related test paths.
- `X(x)` casts literals to `char *`.
- Global declarations: `inacc`, `redo`, `reduce`, and `verbose`.
- `question_struct_type` stores two long words, `msw` and `lsw`, for encoded floating values.
- `one_line_type` stores per-row vector metadata: `error_bit`, `errno_val`, `merror`, source `line`, and up to three encoded values in `qs`.
- `MVEC_START` and `MVEC_END` define vector-array boilerplate.
- `VECOPEN` and `VECCLOSE` generate vector source files and `test_<name>` wrappers.
- `double_type`, `int_scan_type`, `int_type`, `ddouble_type`, `sprint_double_type`, and `sprint_int_type` describe conversion and formatting test datasets.
- Suite prototypes include `test_ieee`, `test_math2`, `test_math`, `test_string`, `test_is`, and `test_cvt`.
- Helper prototypes include `line`, `test_mok`, `test_iok`, `test_eok`, `test_sok`, `test_scok`, and `newfunc`.

## Control Flow

The header has no runtime control flow, but it shapes control flow elsewhere. Vector files use the table type and generated-wrapper pattern. Procedural tests call the declared helpers to set active function names, record line numbers, and compare values.

The `VECOPEN` and `VECCLOSE` macros are file-generation control flow: they open a `<name>_vec.c`, emit the include/table boilerplate, and emit a wrapper that calls `run_vector_1`.

## Dependencies

- Newlib and C headers: `<_ansi.h>`, `<math.h>`, `<float.h>`, `<ieeefp.h>`, and `<stdio.h>`.
- External implementation of `run_vector_1`, referenced by generated wrappers but not prototyped in this header.
- Implementations of the suite and assertion helpers in the test sources.

No unlisted files were researched beyond noting unresolved declarations from this header's perspective.

## Integration Points

`test.h` is included by all listed source files. It is the contract between generated vector tables, procedural suites, and the central driver. The structures here determine how hex words in vector files are decoded and how conversion datasets are interpreted.

The suite prototypes let `test.c` call `test_string`, `test_is`, and `test_ieee`, while vector wrappers include this header to call the generic runner.

## Risks

- Several function declarations omit prototypes, such as `void checkf();` and `void enter();`, which weakens type checking.
- `one_line_type` uses `char` for metadata fields, so values and signedness depend on target `char` behavior.
- The vector-generation macros emit old-style wrapper definitions and cast function pointers to `char *`.
- `run_vector_1` is used by generated code but not declared here, risking implicit declaration issues in strict builds.
- Encoded floating words assume compatible `long` width and IEEE representation.

## Test and Build Signals

Build health is visible through successful compilation of all test sources that include this header. Type or prototype mismatches around generated wrappers, `one_line_type`, or helper functions are early signals that the harness contract has drifted. Runtime signals come indirectly through the helpers and vector runner declared or shaped here.
