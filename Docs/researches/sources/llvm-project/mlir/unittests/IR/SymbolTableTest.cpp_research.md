# Research: sources/llvm-project/mlir/unittests/IR/SymbolTableTest.cpp

## Purpose
`SymbolTableTest.cpp` exercises symbol use replacement and visibility behavior for symbol-like operations supplied by the MLIR test dialect.

## Important APIs and Data Structures
`SymbolTable`, `replaceAllSymbolUses`, `SymbolOpInterface`, `FunctionOpInterface`, `CallOpInterface`, `SymbolRefAttr`, `parseSourceString`, `verify`, `MLIRContext`, and the external `test::registerTestDialect` hook.

## Control Flow
The fixture registers the test dialect, parses a module containing two test functions, creates a `SymbolTable`, then applies replacement through both operation-based and `StringAttr`-based APIs over module, region, and function scopes. After each replacement it verifies the module and walks calls in `foo` to confirm the callee leaf reference was rewritten to `baz`. A separate visibility test captures diagnostics while attempting unsupported public, nested, and private visibility updates.

## Dependencies
Depends on MLIR symbol table, builtin ops, verifier, parser, call/function interfaces, and the test dialect definitions from the MLIR test library.

## Integration Points
These tests guard the symbol APIs used by passes that rename functions, update call sites, or enforce symbol visibility policies across nested symbol tables.

## Risks
Replacement scope mistakes can update too much or too little IR. Callable attributes must remain `SymbolRefAttr` shaped. Visibility setters must emit diagnostics without mutating operations that intentionally override visibility control.

## Test and Build Signals
Passing `ReplaceAllSymbolUsesTest.*` and `SymbolOpInterface.Visibility` under the MLIR IR unit test target confirms the relevant symbol paths still parse, verify, and diagnose as expected.
