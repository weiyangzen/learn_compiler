# Research: sources/llvm-project/mlir/tools/mlir-tblgen/RewriterGen.cpp

## Purpose
`RewriterGen.cpp` implements the `gen-rewriters` backend for MLIR Declarative Rewrite Rules. It converts TableGen `Pattern` records into C++ `RewritePattern` subclasses, including match logic, rewrite construction logic, static helper matchers for repeated DAGs, and static type/attribute/property constraint verifier functions.

## Important APIs/Data Structures
The central type is `PatternEmitter`, which owns a `Pattern`, `SymbolInfoMap`, `FmtContext`, and `raw_indented_ostream`. It emits matching and rewriting for `DagNode` and `DagLeaf` constructs. `StaticMatcherHelper` tracks DAG reference counts, topological order, generated matcher names, uniqued constraints, and a `StaticVerifierFunctionEmitter`. Key TableGen wrappers include `Pattern`, `Operator`, `NamedTypeConstraint`, `NamedAttribute`, `NamedProperty`, `Attribute`, `Property`, and constraint classes.

## Control Flow
`emitRewriters` gets all `Pattern` records, builds a shared `RecordOperatorMap`, asks `StaticMatcherHelper` to scan patterns, emits static constraint functions and repeated-DAG matchers, then emits one `RewritePattern` subclass per pattern and a `populateWithGenerated` helper. Each `PatternEmitter::emit` declares captured symbols, pushes the root operation into `tblgen_ops`, emits source DAG matching, then emits rewrite logic. Matching dispatches to native-code or op matchers, validates operands, attributes, properties, equality of repeated symbols, and multi-entity constraints. Rewrite logic separates auxiliary result patterns from replacement patterns, builds fused locations, materializes native calls, creates operations, handles variadic values, and finally erases or replaces the matched root op.

## Dependencies
The backend depends on MLIR TableGen support for arguments, attributes, properties, patterns, predicates, types, code formatting, and generated names. It uses LLVM debug/logging, TableGen diagnostics, command-line backend registration, and formatting helpers. Generated code depends on `PatternRewriter`, `RewritePattern`, `Operation`, `Value`, op builders, properties structs, and MLIR diagnostics.

## Integration Points
The `GenRegistration("gen-rewriters", ...)` entry is used by `mlir-tblgen`. Generated C++ is normally included into dialect conversion or canonicalization implementations, where `populateWithGenerated(::mlir::RewritePatternSet &patterns)` registers every emitted pattern.

## Risks
The generator has many fatal validation paths: unsupported nested `either`, unsupported variadic constraints, mismatched result op argument counts, missing `$_self` in native matchers, invalid trailing directives, and missing const builders all stop generation. Rewrite correctness depends on result count accounting, symbol binding, operand segment sizing, and builder availability. Optional attribute constraints use a heuristic to avoid null dereferences, so uncommon constraint templates may still need care.

## Test/Build Signals
Strong signals are successful TableGen generation for dialect `.td` files, clean compilation of generated rewrite C++, and runtime pattern tests that exercise native code calls, variadic/either operands, properties, attributes, supplemental patterns, and multi-result replacement.
