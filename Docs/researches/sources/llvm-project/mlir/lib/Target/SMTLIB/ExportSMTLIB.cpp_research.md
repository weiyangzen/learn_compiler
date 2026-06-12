# Research: sources/llvm-project/mlir/lib/Target/SMTLIB/ExportSMTLIB.cpp

## Purpose
This file implements SMT dialect export to SMT-LIB text and registers the `export-smtlib` `mlir-translate` translation. It walks `smt.solver` scopes, prints sort declarations, declarations, assertions, commands, and expression trees in SMT-LIB syntax.

## Important APIs/data structures
- `smt::exportSMTLIB(Operation *module, llvm::raw_ostream &, const SMTEmissionOptions &)` is the public exporter.
- `smt::registerExportSMTLIBTranslation()` registers the `export-smtlib` translation and the `smtlibexport-inline-single-use-values` option.
- `TypeVisitor` prints SMT types/sorts: `Bool`, `Int`, bit-vectors, arrays, SMT function types, and uninterpreted sorts.
- `VisitorInfo` carries the output stream, SSA-to-string `ValueMap`, indentation level, and open parenthesis count for expression emission.
- `ExpressionVisitor` prints one-result SMT ops, including bit-vector, integer, core, quantifier, and array expressions, using let bindings unless single-use inlining is enabled.
- `StatementVisitor` prints zero-result or stateful ops: constants into the value map, declarations, assertions, reset/push/pop/check-sat/set-logic, and rejects unsupported statement-position ops such as `Int2BVOp`/`BV2IntOp`.
- `Namespace` generates stable unique SMT names, and `llvm::ScopedHashTable` scopes SSA names across nested expression/quantifier contexts.

## Control Flow
`exportSMTLIB` validates that the input operation has exactly one one-block region, then walks all nested `SolverOp`s. For each solver, `emit` rejects solver inputs/results, scans the solver body to declare uninterpreted sorts and reject non-SMT dialect ops, creates a fresh value map and namespace, then walks operations with `StatementVisitor`. Assertions seed an expression worklist, `ExpressionVisitor::printExpression` recursively ensures operands are available before printing a defining op, and the final assertion expression closes all pending let parentheses. Quantifiers create scoped names for bound region arguments, print optional weights/patterns, and emit the yielded body expression. `emitReset` appends a final reset command.

## Dependencies
The file depends on SMT dialect operations/types/visitors, arith utilities, func dialect registration, MLIR indented streams, SMT namespace support, `mlir-translate` registration, LLVM scoped hash tables, string refs, command-line option support, and raw streams.

## Integration Points
The translation registration inserts `func`, `arith`, and `smt` dialects so solver scopes can appear inside functions/modules. The exporter is consumed by tools linking `MLIRExportSMTLIB`, especially `mlir-translate`. The visitor pattern depends on generated or dialect-provided SMT visitor dispatch from `SMTVisitors.h`.

## Risks
Only operations explicitly handled by the visitors are guaranteed to produce SMT-LIB syntax; unhandled expression ops are silently treated as success in `ExpressionVisitor`, which can hide missing emission if new ops are added without visitor methods. `CheckOp` requires sat/unknown/unsat regions to be empty except terminators. The solver body must not contain non-SMT dialect ops, even though enclosing func/module dialects are registered. Single-use inlining can cause large strings and poor performance. Quantifier `no-pattern` is unsupported and emits an error.

## Test/build signals
Tests should cover type printing, declarations, constants, bit-vector/int/core/array expressions, assertions with let bindings, optional single-use inlining, quantifier weights and patterns, unsupported no-pattern errors, uninterpreted sort arity conflicts, non-SMT op rejection, empty check regions, multiple solver scopes, and final reset behavior. Build signals include successful linkage to SMT visitors, namespace support, and `TranslateFromMLIRRegistration`.
