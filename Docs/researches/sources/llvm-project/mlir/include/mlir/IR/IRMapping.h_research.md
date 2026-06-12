# Research: sources/llvm-project/mlir/include/mlir/IR/IRMapping.h

## Purpose
`IRMapping.h` defines `mlir::IRMapping`, a small utility for tracking replacements between related MLIR IR entities. It is primarily used by cloning, outlining, rewriting, and transformations that need to remap SSA values, blocks, and operations from an original IR fragment to a copied or transformed fragment.

## Important APIs/Data Structures
- `IRMapping` owns three `DenseMap`s: `DenseMap<Value, Value>`, `DenseMap<Block *, Block *>`, and `DenseMap<Operation *, Operation *>`.
- `map(Value, Value)`, `map(Block *, Block *)`, and `map(Operation *, Operation *)` insert or overwrite one mapping.
- The range `map(S &&from, T &&to)` overload zips two ranges and maps corresponding values.
- `erase`, `contains`, `lookupOrNull`, `lookupOrDefault`, and `lookup` are templated over the entity kind.
- `getValueMap`, `getBlockMap`, and `getOperationMap` expose the held maps for inspection.

## Control Flow
The type of the input key selects the internal map through `getMap<T>()`. Lookups first choose the corresponding map, search for the key, and either return the mapped target, `nullptr`, the original key, or assert depending on the lookup variant. Range mapping uses `llvm::zip` and delegates each pair to the scalar `map` overloads. `clear()` currently clears only the value map.

## Dependencies
The file includes `mlir/IR/Block.h`, which brings in `Value`, `Block`, `Operation`, and LLVM `DenseMap` support needed for the mapping keys. It relies on standard type traits for overload selection and type-directed map dispatch.

## Integration Points
`IRMapping` is a common helper for APIs that clone regions, blocks, operations, or values. It is passed through transformation code so each cloned operand, successor, or nested operation can be reconnected to its corresponding new entity. Consumers commonly use `lookupOrDefault` when unmapped values are allowed to reference the original IR, and `lookup` when all entities must have been remapped.

## Risks
`lookup` asserts when the key is missing, so it is unsafe for partially populated mappings. Range `map` assumes the source and target ranges align; mismatched ranges can silently drop trailing elements through `zip`. `clear()` only clears `valueMap`, leaving block and operation mappings intact; users expecting a full reset must handle that behavior carefully. The templated dispatch depends on convertibility to `Value`, `Block *`, or `Operation *`, so unusual wrapper types may select an unexpected path.

## Test/Build Signals
Unit tests should check value, block, and operation mapping independently; overwrite behavior; missing-key behavior for `lookupOrNull` and `lookupOrDefault`; assertion-sensitive paths in debug builds; and range mapping. Tests or code review should specifically verify whether a call to `clear()` needs to remove only value mappings or all mappings.
