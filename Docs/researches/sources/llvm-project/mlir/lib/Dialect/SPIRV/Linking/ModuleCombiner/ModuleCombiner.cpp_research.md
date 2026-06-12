# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Linking/ModuleCombiner/ModuleCombiner.cpp

## Purpose
This file implements `mlir::spirv::combine`, a library routine that merges multiple `spirv::ModuleOp` instances into one compatible module while renaming conflicting symbols and deduplicating equivalent symbols.

## Important APIs/data structures
Important helpers include `renameSymbol`, `updateSymbolAndAllUses`, and `computeHash`. `SymbolRenameListener` can be notified when symbols are renamed. `symNameToModuleMap` tracks which original module owns a symbol already placed in the combined module. Deduplication uses `DenseMap<llvm::hash_code, SymbolOpInterface>`.

## Control flow
The combiner rejects empty input and rejects modules whose addressing model, memory model, or VCE triple differ from the first module. It creates a new module, clones each input, renames existing combined-module non-functions that conflict with the incoming module, then renames incoming symbols that conflict with the combined module. It inserts cloned ops and finally deduplicates non-function symbol ops with identical non-symbol attributes by redirecting symbol uses and erasing duplicates.

## Dependencies
The implementation depends on SPIR-V ops, MLIR symbol APIs, builders, attributes, LLVM hashing, `StringMap`, and STL extras.

## Integration points
This routine is the core SPIR-V linking primitive for module-level composition. It relies on `SymbolTable::replaceAllSymbolUses` for reference correctness and on `spirv::ModuleOp` creation semantics for module metadata.

## Risks
`computeHash` does not perform deep equality after hash collision, so distinct symbols with colliding hash codes could be incorrectly deduplicated. Function deduplication is explicitly unsupported. Rename suffix search is bounded by `maxFreeID`. Listener bookkeeping must stay synchronized when combined-module symbols are renamed repeatedly.

## Test/build signals
Tests should cover incompatible module rejection, conflicts between functions and non-functions, listener notifications for both incoming and existing symbols, symbol-use rewrites, deduplication of globals/spec constants, and non-deduplication of functions.
