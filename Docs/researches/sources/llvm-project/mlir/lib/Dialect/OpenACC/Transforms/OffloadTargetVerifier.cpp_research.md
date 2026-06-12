# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/OffloadTargetVerifier.cpp

## Purpose
Verifies that values and symbols used inside offload regions are valid for the selected offload target.

## Important APIs/data structures
The pass is `OffloadTargetVerifier`. It uses `OffloadRegionOpInterface`, `Liveness`, `SymbolTable::getSymbolUses`, `OpenACCSupport::isValidValueUse`, `OpenACCSupport::isValidSymbolUse`, pass options `deviceType` and `softCheck`, and OpenACC compute op categories.

## Control Flow
For each offload-region op in a function, the pass rejects host/multicore ACC compute verification as NYI, computes illegal live-ins with liveness on the region entry block, collects illegal symbol uses through symbol-table traversal, emits warnings in soft-check mode or NYI diagnostics otherwise, and signals pass failure if hard-check errors occurred.

## Dependencies
Depends on Liveness analysis, Func, OpenACC analysis/dialect/transforms, symbol table support, and debug utilities.

## Integration Points
Acts as a validation gate after implicit data, declare, routine, and canonicalization passes. It uses cached parent OpenACC support when available to share module-level legality behavior.

## Risks
Only the first region of each offload op is checked. Host and multicore verification for ACC compute constructs is explicitly not implemented. Soft mode reports diagnostics but does not fail, so pipelines must choose the mode intentionally.

## Test/build signals
Tests should cover legal mapped live-ins, illegal pointer live-ins, legal and illegal symbols, soft-check warnings/remarks, hard failure, parent-analysis fallback, and host/multicore NYI behavior.
