# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/OpenACCUtils.cpp

## Purpose
Provides shared OpenACC semantic utilities for region lookup, variable naming, type classification, symbol/value validity, default clause lookup, data-clause dominance, and remark emission.

## Important APIs/data structures
Key functions include `getEnclosingComputeOp`, `getACCOperandForBlockArg`, `getACCDataClauseOpForBlockArg`, `isOnlyUsedByPrivateClauses`, `isOnlyUsedByReductionClauses`, `getDefaultAttr`, `getTypeCategory`, `getVariableName`, `getRecipeName`, `getBaseEntity`, `isValidSymbolUse`, `isDeviceValue`, `isValidValueUse`, `getDominatingDataClauses`, and `emitRemark`.

## Control Flow
Most helpers perform local structural checks. `getDefaultAttr` walks parent ops outward until it finds a compute/data default clause. `getVariableName` traces defining ops and view sources. `isValidSymbolUse` resolves the symbol and accepts recipes, device-data globals, routine functions, LLVM intrinsics, or declared symbols. `getDominatingDataClauses` combines direct compute operands, enclosing data operands, and declare-enter operands whose exits post-dominate the compute construct.

## Dependencies
Depends on OpenACC dialect definitions, static value utilities, builtin types, dominance analyses, symbol tables, function and view interfaces, LLVM intrinsics, and MLIR remark infrastructure.

## Integration Points
This is the central legality and naming layer consumed by implicit data/declare, offload verifier, live-in canonicalization, tiling remarks, and recipe generation.

## Risks
Symbol validity is attribute/interface-based and conservative; unsupported but valid runtime symbols may be rejected. `getVariableName` stops at non-view defining ops and may return empty names. Dominating data clauses rely on dominance/post-dominance and only include declare-enter pairs with exits.

## Test/build signals
Tests should cover scalar/device value legality, declared globals, routines, intrinsics, recipes, view-chain names, default clause visibility, data-clause dominance through data constructs and declare-enter/exit, and recipe name sanitization.
