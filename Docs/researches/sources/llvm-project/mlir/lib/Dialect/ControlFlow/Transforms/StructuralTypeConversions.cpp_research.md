# Research: sources/llvm-project/mlir/lib/Dialect/ControlFlow/Transforms/StructuralTypeConversions.cpp

## Purpose
This file provides dialect conversion patterns and legality hooks for structural type conversion of unstructured ControlFlow ops. It rewrites `cf.br`, `cf.cond_br`, and `cf.switch` when operand or successor block argument types are converted, including one-to-N type conversions.

## Important APIs/data structures
The key helpers are `getConvertedBlock`, `flattenValues`, and the conversion patterns `BranchOpConversion`, `CondBranchOpConversion`, and `SwitchOpConversion`. Public entry points are `populateCFStructuralTypeConversions`, `populateCFStructuralTypeConversionTarget`, and `populateCFStructuralTypeConversionsAndLegality`.

## Control flow
Each pattern receives converted adaptor operands. `cf.br` flattens converted successor operands, converts the destination block signature if needed, then recreates the branch to the converted block. `cf.cond_br` separately flattens true and false operands, requires the converted condition to remain a single value, converts both destination block signatures, and recreates the conditional branch preserving branch weights. `cf.switch` converts the default destination and each case destination, then recreates the switch with converted operands and destinations. `getConvertedBlock` is the shared gate that applies the type converter's block signature conversion and rejects mismatches between expected successor operand types and converted block argument types.

## Dependencies
The file depends on ControlFlow ops, pattern rewriting, pass support, and dialect conversion infrastructure. It uses `TypeConverter`, `ConversionPatternRewriter`, `ConversionTarget`, `OneToNOpAdaptor`, and `PatternBenefit`.

## Integration points
Conversion passes that structurally transform function or region signatures can call the populate functions to keep ControlFlow terminators and successor block signatures consistent. The dynamic legality hook marks the covered ops legal only when their operands are legal under the converter.

## Risks
The patterns assume non-entry successor blocks because entry blocks have no predecessors to rewrite through. One-to-N conversion must preserve a single `cf.cond_br` condition; any conversion that expands the condition is rejected. A mismatch between converted branch operands and converted block signatures causes match failure, which can leave conversions incomplete.

## Test/build signals
The file is compiled into `MLIRControlFlowTransforms`. Strong tests include one-to-N conversions across `cf.br`, `cf.cond_br`, and `cf.switch`, branch weight preservation, and negative cases for expanded conditions or signature mismatches.
