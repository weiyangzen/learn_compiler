# Research: sources/llvm-project/mlir/tools/mlir-query/mlir-query.cpp

## Purpose
This file implements the `mlir-query` command-line driver. It registers dialects and matcher names, creates an MLIR context, and delegates interactive/batch query handling to `mlirQueryMain`.

## Important APIs/data structures
- `DialectRegistry` is populated by `registerAllDialects` and optionally `test::registerTestDialect`.
- `query::matcher::Registry` maps textual matcher names to matcher constructors.
- Registered matchers include boolean combinators, definition/user slice queries, operation attribute/name matchers, constant matchers, and numeric/float literal predicates.
- Local type aliases disambiguate overloaded matcher functions before registration.

## Control flow
`main` builds the dialect registry, constructs a matcher registry, registers matchers in alphabetical order, optionally adds the test dialect, creates an `MLIRContext`, and calls `mlirQueryMain`.

## Dependencies
It depends on MLIR IR, matchers, all dialect initialization, query matcher registries, slice matchers, and the query main library. Test builds depend on the test dialect registration.

## Integration points
The file is the bridge between textual query commands and the matcher implementations in `MLIRQueryLib`. It determines which matcher names are available to users.

## Risks
Matcher registration names are user-facing; renaming or removing them breaks scripts/tests. Overloaded matcher functions require correct casts, so type changes in matcher APIs can break compilation.

## Test/build signals
Successful execution should allow `mlir-query` to parse IR with registered dialects and resolve the listed matcher names. Build success in test mode verifies optional test dialect linkage.
