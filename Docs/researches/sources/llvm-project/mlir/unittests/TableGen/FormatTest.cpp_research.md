# Research: sources/llvm-project/mlir/unittests/TableGen/FormatTest.cpp

## Purpose
`FormatTest.cpp` tests MLIR TableGen's format-string substitution helper over literals, positional parameters, named placeholders, escaping, delimiter handling, and mixed substitutions.

## Important APIs and Data Structures
`mlir::tblgen::tgfmt`, `FmtContext`, placeholder registration, positional substitutions, and GoogleMock string matchers.

## Control Flow
Tests call the formatter with empty, literal, malformed, escaped, positional, named, custom-delimited, and mixed format strings. They check output strings and failure behavior for missing parameters or unregistered placeholders.

## Dependencies
Depends on `mlir/TableGen/Format.h` and GoogleMock.

## Integration Points
The formatter is used by TableGen backends that emit C++ code from declarative dialect definitions.

## Risks
Formatter regressions can silently generate wrong C++ or fail on valid TableGen patterns. Dollar escaping and placeholder parsing are common edge cases.

## Test and Build Signals
Passing `FormatTest.*` confirms the TableGen formatter handles expected substitution forms and error cases.
