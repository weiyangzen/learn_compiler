# Research: sources/llvm-project/mlir/test/mlir-tblgen/rewriter-indexing.td

## Purpose
This file tests operand indexing and argument expansion in generated declarative rewrites, especially when operations mix attributes and operands in their TableGen argument DAGs.

## Important APIs/Data Structures
It defines `AOp`, `BOp`, `COp`, and `DOp`, plus native code calls `NativeBuilder` and inline `NativeCodeCall` uses. Patterns `test1` through `test6` cover nested DAG matches, remapped locations, large native argument lists, variadic placeholder expansion with `$3...`, and return type builder expressions.

## Control Flow
The rewriter generator must count only operands when producing `getODSOperands` indices, ignoring attributes that appear in the TableGen argument list. It also emits operation creation code with remapped locations and generated result type vectors populated from matched values, string expressions, and native code call results.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/IR/PatternBase.td`. It depends on DRR lowering, ODS operand indexing, native code call expansion, and return type builder generation.

## Integration Points
This test guards the correctness of generated rewrites for dialects whose ops mix attributes and operands. Incorrect indexing would cause patterns to match or rewrite the wrong values.

## Risks
Generated C++ snippets are text-checked, so helper renaming can break the test. The highest behavioral risk is an off-by-one operand index when attributes appear before operands.

## Test/Build Signals
The run line is `mlir-tblgen -gen-rewriters -I %S/../../include %s | FileCheck %s`. Passing means operand indexing, native argument expansion, and return type emission are generated as expected.
