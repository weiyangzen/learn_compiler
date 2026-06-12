# Research: sources/llvm-project/mlir/lib/TableGen/Pattern.cpp

## Purpose
This file implements wrappers and symbol analysis for MLIR rewrite pattern TableGen records. It interprets pattern DAGs, native code calls, constraints, result bindings, benefit calculation, source locations, and symbol-to-value mappings used by pattern code generators.

## Important APIs/data structures
`DagLeaf` classifies and extracts constraint, property, constant attribute/property, enum case, string attribute, and native-code leaf data. `DagNode` classifies operation nodes and directives such as `replaceWithValue`, `location`, `returnType`, `either`, and `variadic`.

`SymbolInfoMap` stores symbols bound in source/result patterns. Its nested `SymbolInfo` models attributes, properties, operands, values, multiple values, and op results, with helpers for variable declarations and use expressions. `Pattern` wraps a pattern record and exposes source/result/supplemental DAGs, constraints, benefit, locations, root op, and bound-symbol collection.

## Control Flow
`DagLeaf` and `DagNode` inspect TableGen initializers to decide whether records are operations, constraints, native code, constants, or directives. `DagNode::getDialectOp()` memoizes `Operator` wrappers in a shared record-to-operator map.

`Pattern::collectSourcePatternBoundSymbols()` recursively walks the source DAG and binds operation results, operation arguments, native-code arguments, variadic sub-elements, and `either` alternatives. It then calls `assignUniqueAlternativeNames()` to disambiguate repeated operand names. `collectResultPatternBoundSymbols()` walks each result pattern and binds native-code return symbols. `getConstraints()` parses additional multi-entity constraints from DAG records. `getBenefit()` combines source operation count with `benefitDelta`.

Symbol use helpers distinguish value ranges, single values, optional operands, variadic operands/results, and multiple native-code returns, producing generated C++ snippets for rewrite code.

## Dependencies
The file depends on `mlir/TableGen/Pattern.h`, `Operator`, `Constraint`, `Property`, `EnumInfo`, LLVM string/path/debug utilities, and LLVM TableGen `Record`, `DagInit`, `DefInit`, and `IntInit`.

## Integration Points
Pattern generators use this file to bind TableGen pattern symbols to generated rewrite code variables and operands. `CodeGenHelpers.cpp` can collect `DagLeaf` constraints for static verifier/matcher helpers. `Operator.cpp` supplies operation schemas for DAG op nodes.

## Risks
Recursive DAG analysis has many fatal-error paths for duplicate symbols, unsupported bindings, argument-count mismatches, and unsupported property constraints. Symbol names with trailing `__<index>` have special value-pack meaning. Variadic and `either` handling is subtle and must stay aligned with pattern generator expectations.

## Test/build signals
Rewrite pattern TableGen tests and generated pattern compilation are key. Failures usually appear as `mlir-tblgen` fatal errors for symbol binding, bad generated rewrite variable types, or changed generated pattern benefits/locations.
