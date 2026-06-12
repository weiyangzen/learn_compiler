# Research: sources/llvm-project/mlir/include/mlir/Dialect/ControlFlow/Transforms/StructuralTypeConversions.h

## Purpose
Declares helpers for structural type conversion of ControlFlow branch operations and legality.

## Important APIs/Data Structures
APIs are `populateCFStructuralTypeConversionsAndLegality`, `populateCFStructuralTypeConversions`, and `populateCFStructuralTypeConversionTarget`. They work with `TypeConverter`, `RewritePatternSet`, and `ConversionTarget`.

## Control Flow
Conversion pipelines call the combined helper or the pattern/target helpers separately. Patterns rewrite `cf` terminators and successor operands as block argument types change, while legality marks converted `cf` operations acceptable to dialect conversion.

## Dependencies
Includes MLIR pattern matching and forward-declares conversion infrastructure.

## Integration Points
Integrated by dialect conversion passes where block argument or function signature types are converted and `cf.br`/`cf.cond_br`/`cf.switch` must be updated consistently.

## Risks
Structural conversions can invalidate CFG edges if successor operand remapping is incomplete. Legality must be aligned with the same `TypeConverter` as the rewrite patterns.

## Test/Build Signals
Build signals are compilation of conversion utilities. Tests should cover branch operand conversion, switch case operand conversion, and failure modes for unconvertible successor types.
