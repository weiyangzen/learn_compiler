# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCUtils.h

## Purpose
`OpenACCUtils.h` declares general C++ utility functions for OpenACC analyses, validity checks, data-clause discovery, variable naming, type categorization, and remark emission. It is a shared helper surface for passes that work over OpenACC regions and values.

## Important APIs/Data Structures
- Region/value helpers: `getEnclosingComputeOp`, `getACCOperandForBlockArg`, and `getACCDataClauseOpForBlockArg`.
- Clause-use predicates: `isOnlyUsedByPrivateClauses` and `isOnlyUsedByReductionClauses`.
- Semantic queries: `getDefaultAttr`, `getTypeCategory`, `getVariableName`, `getRecipeName`, `getBaseEntity`, `isDeviceValue`, and `isValidValueUse`.
- Symbol and data coverage helpers: `isValidSymbolUse` and `getDominatingDataClauses`.
- Diagnostics: lazy and eager overloads of `emitRemark`.

## Control Flow
Most functions are queries used by transformation passes before rewriting. `getDominatingDataClauses` combines dominance and post-dominance information to collect visible compute, data, and declare clauses. `emitRemark` delays message construction until remarks are enabled.

## Dependencies
The header includes `OpenACC.h`, MLIR diagnostics and remarks support, LLVM `SmallVector`, `StringRef`, `Twine`, plus C++ `optional` and `string`. It forward-declares `DominanceInfo` and `PostDominanceInfo`.

## Integration Points
Host/device specialization, implicit data attribute analysis, symbol validation, recipe naming, and outlining checks can all use this file. It integrates with op interfaces from `OpenACCOpsInterfaces.td` and type interfaces from `OpenACCTypeInterfaces.td` through generated `OpenACC.h`.

## Risks
Validity queries encode OpenACC semantic rules, so under-approximating may reject legal IR while over-approximating may allow host values into device regions. Dominance/post-dominance based data-clause collection is sensitive to structured region boundaries and declare directive placement. Variable-name recovery through view-like operations can miss names if source dialects fail to attach `acc.var_name`.

## Test/Build Signals
C++ build should validate declarations against implementations. Useful tests include symbol-use validation in compute regions, default-clause lookup through nested regions, data-clause dominance collection with declare operations, and remark emission behavior with remarks enabled and disabled.
