# Research: sources/newlib-cygwin/newlib/libm/test/sprint_ivec.c

## Purpose

`sprint_ivec.c` is a data-vector source for the newlib libm test suite's integer `sprintf` coverage. It does not define executable test logic; instead, it defines a global `sprint_ints` array containing expected formatting cases. Each case records the source line, an integer input value, the expected output string, and the `printf`-style format string that should produce that output.

The table focuses on integer conversions and formatting flags, especially `%d`, `%ld`, `%x`, `%X`, and a small trailing set of `%o` cases. It exercises signed and unsigned-looking values, zero, negative constants, uppercase and lowercase hexadecimal output, alternate form prefixes, width, precision, left justification, zero padding, explicit plus signs, and leading-space sign handling.

## Important APIs and Data Structures

The only declared object is:

```c
sprint_int_type sprint_ints[] = { ... };
```

`sprint_int_type` is supplied by the included local header `test.h`. From the initializer shape, each logical row has four fields:

- `__LINE__`: the line number of the vector row, used by the harness to report the exact failing case.
- integer value: literal inputs include positive hex constants, negative constants, all-ones patterns such as `0xffffffff`, and octal literals near the end.
- expected string: the reference text expected from formatting the value.
- format string: the `sprintf` conversion specification under test.

The array is terminated with a standalone `0` entry before the closing brace. The harness is expected to treat this as a sentinel rather than another four-field case.

## Control Flow

There is no local control flow in this source file. Test execution is data-driven:

1. The file is compiled into the libm test binary or linked test object.
2. The external test harness obtains `sprint_ints`.
3. The harness iterates logical entries until the `0` sentinel.
4. For each entry, it formats the stored integer value with the stored format string.
5. The generated string is compared with the stored expected string, with `__LINE__` available for diagnostics.

The file contains one preprocessor-controlled region:

```c
#ifndef __PCCNECV70__
...
#endif
```

Most of the generated vector is inside this guard. When `__PCCNECV70__` is defined, those guarded cases are skipped and only the unguarded opening cases plus the final octal/hex cases remain.

## Dependencies

The direct dependency is the local header:

```c
#include "test.h"
```

That header must define `sprint_int_type` in a way that matches the row initializer layout and the sentinel convention. The file also depends implicitly on a companion test harness that knows the global symbol name `sprint_ints`, understands how to walk the array, and calls an integer `sprintf` or equivalent formatting routine.

There are no standard library calls, local helper functions, or included system headers in this file.

## Integration Points

`sprint_ivec.c` integrates with the newlib math test infrastructure as a compiled data provider. The important integration contract is the exact global symbol name and row encoding of `sprint_ints`; changing either would break consumers that include or link this vector.

The vector's expected strings encode C library formatting behavior. It is therefore an integration point between the test suite and newlib's formatted-output implementation, especially integer handling shared by `sprintf`, `printf`, and related stdio formatting paths.

The `__PCCNECV70__` guard is also an integration point for platform/compiler compatibility. It indicates that at least one target configuration cannot use the full generated vector as-is, likely because some cases depend on integer formatting, literal handling, or ABI behavior that differs for that environment.

## Risks

The vector relies on the exact representation and promoted type behavior expected by the harness. Hex literals such as `0xffffffff` and values with the high bit set can be sensitive to the width of `int`, `long`, and the type selected by the compiler for integer constants. If `sprint_int_type` or the test harness assumes a different width or signedness than the compiler uses for these literals, expected strings can become misleading.

Many cases intentionally combine flags, width, and precision in unusual ways, including ignored flags such as zero padding when precision is present. These are valuable edge cases but also make the table fragile if a maintainer edits expected strings manually without checking the formatting standard and the harness's argument type.

The `__LINE__` diagnostic values are useful only if the table remains in source form. Reformatting, inserting, or deleting rows changes line numbers. That is normally acceptable for diagnostics, but any generated baseline or external failure mapping that assumes stable line numbers would become stale.

The sentinel is a single `0` rather than a fully structured row. Any change to `sprint_int_type` must preserve a representation where this initializer remains valid and distinguishable from real rows.

## Test/Build Signals

Successful compilation signals that `test.h` provides a compatible `sprint_int_type` and that all integer, string, and format initializers fit that type. A compile failure in this file would most likely indicate a mismatch in the vector structure, an unavailable header, or target-specific integer literal handling.

Runtime pass/fail signals come from the external `sprintf` vector harness. Failures should identify the `__LINE__` value of the mismatched row, the input integer, the format string, the expected output, and the actual formatted output. Because this file has no executable code, meaningful behavioral validation requires building and running the surrounding newlib test target that consumes `sprint_ints`.

The `__PCCNECV70__` build defines a reduced test surface. A passing result on that target does not imply all rows in this file have been exercised; it only validates the cases outside the guarded block.
