# Research: sources/llvm-project/mlir/test/mlir-tblgen/rewriter-static-matcher.td

## Purpose
This file tests generation and reuse of static matcher helper functions in declarative rewrite rules, including type, attribute, and property constraints.

## Important APIs/Data Structures
It defines operations `AOp`, `BOp`, `COp`, `DOp`, `EOp`, and `FOp`, a native builder `Foo`, and a property constraint `NonNegProp`. Patterns intentionally reuse identical DAG matcher structures and property/type constraints so the generator can emit shared static helpers.

## Control Flow
`mlir-tblgen -gen-rewriters` emits local type, attribute, and property constraint helpers, then emits `static_dag_matcher` functions. FileCheck verifies the helpers are generated, reused across multiple patterns, and called from pattern-specific `matchAndRewrite` code. It also checks variadic replacement values from a native code call.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/PatternBase.td`. It depends on DRR matching, constraint generation, property constraints, and variadic result construction.

## Integration Points
This test protects code generation quality and correctness for repeated nested matchers. Reuse reduces generated code size and keeps constraint behavior consistent across related rewrite patterns.

## Risks
The exact helper names are intentionally matched with regex captures, but the test still depends on generated control structure. If static matcher reuse is disabled, behavior might still be correct but generated code size would regress.

## Test/Build Signals
The run line is `mlir-tblgen -gen-rewriters -I %S/../../include %s | FileCheck %s`. Passing means duplicate DAG matcher patterns and property/type constraints are factored as expected.
