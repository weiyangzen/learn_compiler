# Research: sources/llvm-project/mlir/test/tblgen-lsp-server/include/included.td

## Purpose
This small TableGen file exists to test include handling in tblgen LSP server scenarios. It defines a single class whose argument can be discovered through an included file.

## Important APIs/data structures
- `IncludedClass` is the only definition.
- `int arg = 10` provides a named field with a documentation comment for include-resolution tests.

## Control flow
There is no runtime control flow. TableGen or LSP test inputs include this file, and the server/parser must resolve the class and its documented field from the include path.

## Dependencies
It has no includes of its own. Its only dependency is the TableGen parser and the test harness that places it on an include path.

## Integration points
The file integrates with tblgen LSP tests that validate symbol lookup, hover, completion, or diagnostics across included files. It is excluded from direct lit discovery by the local lit config in the parent test directory.

## Risks
Because the file is intentionally minimal, renaming the class or field can invalidate tests that refer to it indirectly. Removing the comment may affect documentation/hover coverage.

## Test/build signals
The build signal is successful TableGen parsing when included by another test. There is no direct `RUN` line in this file.
