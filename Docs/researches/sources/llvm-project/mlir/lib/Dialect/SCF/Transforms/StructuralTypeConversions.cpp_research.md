# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Transforms/StructuralTypeConversions.cpp

## Purpose
This file provides dialect-conversion patterns and legality rules for structural 1:N type conversions of SCF control-flow operations. It lets result, iter arg, yield, and condition operand types expand or change consistently across `scf.for`, `scf.if`, `scf.while`, and `scf.index_switch`.

## Important APIs/data structures
- `populateSCFStructuralTypeConversions` registers conversion patterns.
- `populateSCFStructuralTypeConversionTarget` registers dynamic legality.
- `populateSCFStructuralTypeConversionsAndLegality` combines both.
- `Structural1ToNConversionPattern<SourceOp, ConcretePattern>` is the CRTP base that converts result types, delegates op reconstruction, and replaces each original result with a value range.
- `ConvertForOpTypes`, `ConvertIfOpTypes`, `ConvertWhileOpTypes`, and `ConvertIndexSwitchOpTypes` rebuild structural ops with converted result/operand lists.
- `ConvertYieldOpTypes` and `ConvertConditionOpTypes` update SCF terminators.

## Control Flow
The CRTP base converts each original result type using the `TypeConverter`, records offsets for expanded result ranges, asks the derived pattern to create a converted operation, and replaces the original op with packed result ranges. `ConvertForOpTypes` converts region types, recreates the loop with flattened init args, preserves attributes, erases the placeholder body, and inlines the converted original region. `IfOp`, `WhileOp`, and `IndexSwitchOp` variants similarly create new structural ops and inline original regions. Yield and condition patterns flatten converted operands so terminators match the converted parent op contracts. Dynamic legality checks ensure only relevant SCF ops with legal results, operands, or full op types remain.

## Dependencies
The file depends on SCF IR, SCF pattern declarations, MLIR dialect conversion, and `<optional>`. It relies on the dialect conversion framework's 1:N adaptor support and materialization behavior.

## Integration Points
These helpers are meant for passes that convert element or aggregate types while preserving SCF structure. They are especially relevant for type conversions that split one logical value into multiple SSA values. The conversion target hooks make these patterns easy to add to a broader conversion pipeline.

## Risks
Region inlining is chosen deliberately instead of cloning so the conversion driver can continue processing nested ops in its worklist. Changing that behavior can break recursive conversion. `ConvertForOpTypes` cannot update result types in place because dialect conversion would not track required materializations. Terminator conversions must stay aligned with the subset of SCF ops that use `scf.yield`.

## Test/build signals
Tests should cover 1:1 and 1:N conversion of for/if/while/index_switch results, iter args, yields, and while conditions; preservation of attributes; dynamic legality before and after conversion; and nested-region conversion. Build signals include dialect conversion APIs and SCF IR.
