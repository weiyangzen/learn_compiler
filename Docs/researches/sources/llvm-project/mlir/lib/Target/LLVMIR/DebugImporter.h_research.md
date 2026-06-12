# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/DebugImporter.h

## Purpose
Declares the LLVM-to-MLIR debug metadata importer and its cache/state.

## Important APIs/data structures
`DebugImporter` constructor, public translation methods for locations, expressions, global variable expressions, function locations, and DINodes, plus typed `translateImpl` overload declarations.

## Control Flow
The header defines the importer surface used by module import code and the private state needed to cache distinct IDs, recursive IDs, and cyclic replacements.

## Dependencies
Depends on LLVM debug metadata headers, MLIR LLVM dialect attributes, builtin modules, contexts, and `CyclicReplacerCache`.

## Integration Points
Pairs with `DebugImporter.cpp` and is included by LLVMIR import implementation code to translate debug information while building MLIR modules.

## Risks
The public template `translate(DINodeT *)` assumes a matching `translateImpl` overload exists. State maps are pointer-keyed to LLVM metadata nodes and are valid only for the lifetime of the imported LLVM module.

## Test/build signals
Compile signal comes from all declared overloads matching definitions. Tests should exercise typed translation calls and recursive metadata paths.
