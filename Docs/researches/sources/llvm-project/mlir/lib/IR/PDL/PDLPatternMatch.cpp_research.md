# Research: sources/llvm-project/mlir/lib/IR/PDL/PDLPatternMatch.cpp

## Purpose
`PDLPatternMatch.cpp` implements small runtime pieces for PDL pattern support: printing dynamically typed `PDLValue` instances and merging/configuring `PDLPatternModule` state.

## Important APIs/data structures
- `PDLValue` wraps one of several kinds: `Attribute`, `Operation *`, `Type`, `TypeRange`, `Value`, or `ValueRange`, and provides value and kind printing.
- `PDLPatternModule` owns or references a PDL module operation plus registered native constraint functions, rewrite functions, config objects, and an operation-to-config map.
- `PDLConstraintFunction` and `PDLRewriteFunction` registries are keyed by string name.
- `PDLPatternConfigSet` is attached to symbol-like pattern operations through the config map.

## Control Flow
`PDLValue::print` handles null values first, then switches on the stored kind and casts to the corresponding MLIR type. Range kinds print with LLVM interleaving. `PDLPatternModule::mergeIn` ignores empty modules, moves function registries and configs from the other module, steals the whole module if this module is empty, or splices the other module body operations into this module body. Config attachment walks the module and records config only for operations with the symbol trait. Function registration uses `try_emplace`, allowing duplicate names to keep the first registered implementation.

## Dependencies
The file depends on `mlir/IR/PatternMatch.h` and LLVM `InterleavedRange`. It uses MLIR module operations, operation walking, symbol traits, ranges, and raw streams.

## Integration Points
PDL pattern loading, pattern bytecode/native interop, and rewrite driver setup use this file to combine pattern modules and register native callbacks. Config attachment bridges external pattern configuration to symbol-like pattern operations without depending on a concrete PDL dialect operation class in this file.

## Risks
Duplicate constraint or rewrite registrations are silently ignored, so mismatched implementations for the same name are not diagnosed. Merging splices operations between module bodies and assumes both modules are valid `ModuleOp` containers. Config attachment is trait-based; non-symbol pattern carriers would not get config entries.

## Test/build signals
Useful tests include PDL module merge behavior, duplicate native function names, config attachment to symbol pattern ops, and printing all `PDLValue` kinds including null values. Build coverage comes from PDL pattern infrastructure and any generated/native pattern registration code.
