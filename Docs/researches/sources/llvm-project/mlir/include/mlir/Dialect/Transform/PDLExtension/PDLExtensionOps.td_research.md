# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/PDLExtension/PDLExtensionOps.td

## Purpose
Declares PDL-powered Transform dialect extension operations for matching payload IR using named PDL patterns.

## Important APIs/data structures
Defines `transform.pdl_match` and `transform.with_pdl_patterns`. `PDLMatchOp` takes a root handle and pattern symbol, returning matched payload handles. `WithPDLPatternsOp` is a possible top-level transform op with `SymbolTable`, `NoTerminator`, `OpAsmOpInterface`, and memory effects.

## Control flow
`with_pdl_patterns` contains named `pdl.pattern` definitions plus one transform operation to execute with those patterns available. `pdl_match` looks up the named pattern in the closest surrounding pattern container and walks payload IR under the root handle to collect matches.

## Dependencies
Includes Transform dialect, Transform interfaces, side-effect interfaces, asm interface, and symbol interfaces.

## Integration points
Bridges MLIR PDL pattern matching into Transform dialect handle production. `with_pdl_patterns` can be used as a top-level transform op or nested with a provided root.

## Risks
Pattern lookup/compilation failure is an operational failure. The PDL pattern is expected to use a `pdl.rewrite` terminator targeting the special transform dialect rewriter; malformed patterns must be rejected.

## Test/build signals
Parser/printer tests should cover both ops. Interpreter tests should cover successful matching, no-match success, missing pattern failure, invalid pattern diagnostics, and top-level block argument mapping.
