# Research: sources/llvm-project/mlir/lib/Conversion/SCFToEmitC/SCFToEmitC.cpp

## Purpose
Converts selected SCF operations to EmitC operations. It translates SSA-yielding structured control flow into imperative EmitC constructs with explicit mutable variables for results and loop-carried state.

## Important APIs/data structures
Defines `SCFToEmitCDialectInterface`, `SCFToEmitCPass`, and conversion patterns for `ForOp`, `IfOp`, `IndexSwitchOp`, and `WhileOp`. Helpers include `createVariablesForResults`, `assignValues`, `loadValues`, `lowerYield`, and `lowerRegion`.

## Control Flow
The pass configures a type converter with supported EmitC types and size_t conversions, marks target SCF ops illegal, and applies partial conversion. `scf.for` becomes `emitc.for`; result variables are initialized from iter args, loaded at loop entry, assigned on yield, and loaded after the loop. `scf.if` and `scf.index_switch` lower regions into EmitC regions with yield assignments. `scf.while` lowers to `emitc.do`, using variables for loop state and a boolean condition variable, wrapping the after region in an EmitC `if` when needed.

## Dependencies
Uses ConvertToEmitC interface, EmitC dialect and type conversions, SCF dialect, dialect conversion, builders, pattern matching, and logical result utilities.

## Integration Points
Registered as an SCF dialect extension for generic convert-to-EmitC pipelines via `registerConvertSCFToEmitCInterface`. Direct users can call `populateSCFToEmitCConversionPatterns`.

## Risks
Unsigned `scf.for` is not supported. EmitC array result types cannot be represented as mutable variables. `WhileLowering` is stateful and depends on careful region type conversion and remapping around `scf.condition` and `scf.yield`.

## Test/build signals
Tests should cover result-producing loops/ifs/switches, while loops with and without nontrivial after regions, unsupported unsigned loops, unsupported array results, type conversion failures, and generated EmitC variable/load/assign structure.
