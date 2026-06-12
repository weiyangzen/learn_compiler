# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Linking/ModuleCombiner.h

## Purpose
Declares the SPIR-V module combiner entry point for merging multiple `spirv.module` operations into one combined module while resolving symbol conflicts and deduplicating selected equivalent module-level operations.

## Important APIs/data structures
- `SymbolRenameListener` is a callback invoked when a symbol from an input module is renamed.
- `combine(ArrayRef<spirv::ModuleOp>, OpBuilder &, SymbolRenameListener)` returns an owning reference to the combined module or null on failure.
- The documented conflict policy renames functions or non-function symbols depending on the conflict type.
- Deduplication covers global variables with matching descriptor set/binding or builtin, and spec constants with matching `spec_id`.

## Control flow
The combiner works in two conceptual phases: first resolve symbol-name conflicts across input modules, then deduplicate equivalent module-level entities after merging. All references to renamed or deduplicated symbols must be updated consistently.

## Dependencies
Depends on `OwningOpRef`, `OpBuilder`, LLVM support aliases, and `spirv::ModuleOp`.

## Integration points
Used by SPIR-V linking pipelines or tools that need to combine per-kernel/per-library SPIR-V modules. It interacts with symbol tables, global variables, spec constants, functions, and entry-point references.

## Risks
- Function deduplication is explicitly unsupported, so merged modules may retain duplicate bodies under different symbols.
- Rename listener lifetimes are caller-sensitive because callback `StringRef` storage must be retained if used later.
- Symbol reference updates are correctness-critical; missed references would create invalid modules.

## Test/build signals
Tests should merge modules with function/function, function/non-function, and non-function/non-function conflicts; duplicate globals/spec constants; and verify both resulting symbols and all uses. Build signal is successful compilation of the SPIR-V linking library and any tool using `combine`.
