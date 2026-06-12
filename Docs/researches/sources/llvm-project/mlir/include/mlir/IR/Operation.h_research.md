# Research: sources/llvm-project/mlir/include/mlir/IR/Operation.h

## Purpose

`Operation.h` declares `mlir::Operation`, the core heap-allocated IR node used to represent MLIR operations. The header defines the public contract for creating, cloning, moving, printing, walking, mutating, folding, and inspecting operations, and documents the low-level storage model: results are allocated immediately before the `Operation` object, while operands, properties, successors, and regions are stored with `llvm::TrailingObjects`.

## Important APIs/Data Structures

- `Operation::create(...)` has overloads for constructing operations from explicit fields, an existing `DictionaryAttr`, an `OperationState`, or a set of attached `Region` objects.
- `Operation::CloneOptions` controls cloning of regions, operands, and result types. `clone`, `cloneWithoutRegions`, and mapper-based overloads use it to decide how much IR is recursively copied.
- Hierarchy APIs include `getBlock`, `getParentRegion`, `getParentOp`, `getParentOfType`, `getParentWithTrait`, `isAncestor`, and `isProperAncestor`.
- Mutation APIs include `erase`, `remove`, `destroy`, `dropAllReferences`, `dropAllDefinedValueUses`, `moveBefore`, `moveAfter`, and operand replacement helpers.
- Operand APIs expose `setOperands`, `insertOperands`, `eraseOperands`, `getOperands`, `getOpOperands`, `getOperandTypes`, and direct `OpOperand` access.
- Result APIs expose `getNumResults`, `getResult`, `getResults`, `getOpResults`, and `getResultTypes`. Result storage is split between `InlineOpResult` and `OutOfLineOpResult`.
- Attribute APIs separate inherent/properties-backed state from discardable attributes. `getAttr`, `setAttr`, and `removeAttr` consult properties when present, while `getDiscardableAttr*` and `setDiscardableAttrs` operate on discardable attributes directly.
- Region and successor APIs include `getRegions`, `getRegion`, `getBlockOperands`, `getSuccessors`, `getSuccessor`, and `setSuccessor`.
- Folding and trait/interface checks include `fold`, `hasTrait`, `mightHaveTrait`, and `hasPromiseOrImplementsInterface`.
- Walk APIs dispatch to `detail::walk` for one-argument callbacks and stage-aware two-argument callbacks, supporting pre/post order, forward/reverse iteration, skip, and interrupt behavior.
- Use/user APIs include `dropAllUses`, `getUses`, `hasOneUse`, `use_empty`, `isUsedOutsideOfBlock`, and `getUsers`.
- Properties APIs include `getPropertiesStorage`, `getRawPropertiesStorageUnsafe`, `getPropertiesAsAttribute`, `setPropertiesFromAttribute`, `copyProperties`, and `hashProperties`.
- Printing wrappers `OpWithFlags` and `OpWithState` provide stream modifiers around `Operation::print`.
- LLVM casting support specializes `llvm::CastInfo` for `Operation *`, `const Operation *`, `Operation &`, and identity casts.

## Control Flow

Construction starts through static `create` overloads, which allocate an operation with enough prefix storage for results and trailing storage for optional operand storage, properties, successors, regions, and operands. The private constructor records location, name, counts, attributes, properties size, and whether operand storage exists.

IR ownership flows through parent `Block` membership. `erase` removes an operation from its parent and deletes it, `remove` only unlinks it, and `destroy` tears down the heap allocation and subclass data. `dropAllReferences` and `dropAllDefinedValueUses` are the cleanup path for breaking IR use cycles before deletion.

Operand mutation is funneled through `detail::OperandStorage`. Setting or inserting operands updates `OpOperand` use links; erasing operands removes selected use records. Result replacement delegates to `ResultRange` helpers so all result uses are rewritten consistently.

Attribute access checks properties first for registered operations that have property storage. Generic `getAttr`, `hasAttr`, `setAttr`, and `removeAttr` bridge inherent attributes into properties during the migration from attribute dictionaries to properties; discardable APIs bypass that cost and operate directly on the raw dictionary.

Walking delegates to generic walk helpers with callback arity determining whether traversal is simple or `WalkStage` aware. The documented erase rules require post-order traversal or explicit skip after pre-order erasure.

Folding dispatches through the operation name registration hooks and fills a `SmallVectorImpl<OpFoldResult>`. Success can mean in-place mutation with no results or replacement values/attributes in `results`.

## Dependencies

This header depends on MLIR IR primitives from `Block.h`, `BuiltinAttributes.h`, `Diagnostics.h`, `OperationSupport.h`, and `Region.h`, plus `<optional>`. It uses LLVM intrusive list support, `TrailingObjects`, casting, iterator utilities, hash codes, and stream support through included MLIR/LLVM headers. Many named types used here are declared elsewhere in MLIR, including `OperationName`, `RegisteredOperationName`, `OperationState`, `PropertyRef`, `Value`, `OpOperand`, `OpResult`, `IRMapping`, `OpPrintingFlags`, `AsmState`, and `WalkStage`.

## Integration Points

- `Block` owns operations through LLVM intrusive lists and is a friend for parent/order management.
- `Value` and result implementations rely on private result storage helpers.
- `OperationName` and `RegisteredOperationName` provide trait, interface, folding, printing, verification, default attribute, and property hooks.
- `Region` and `BlockOperand` connect operations into nested CFG/region structure.
- `OpDefinition.h` wraps `Operation *` in CRTP operation classes and forwards much of its user-facing API through `OpState` and traits.
- `OpImplementation.h` provides parser/printer abstractions used by operation-specific assembly hooks invoked through `OperationName`.
- LLVM casting infrastructure lets dialect operation wrappers participate in `isa`, `cast`, and `dyn_cast`.

## Risks

- The memory layout is tightly coupled to prefix and trailing allocation. Incorrect counts, properties sizes, or result indexing would corrupt adjacent operation storage.
- Properties storage is represented by raw trailing bytes with a type-erased `PropertyRef`; callers must use the matching registered property type.
- Attribute APIs have different cost and semantics depending on whether properties exist. Using generic `setAttrs` for discardable-only changes is explicitly more expensive.
- `getDiscardableAttrs` treats all attributes as discardable for unregistered operations without properties, which can differ from registered operation behavior.
- Walking callbacks may erase operations only under documented traversal conditions; violating this risks invalid iterators.
- `isBeforeInBlock` is average O(1) but may degrade to O(N) if order indexes need repair.
- Cloning is only generally thread-safe under the constraints described in the header; cloning with outside operands can create cross-thread uses unless remapped.

## Test/Build Signals

- This header is declaration-heavy and should be validated by compiling MLIR IR users and dialect operation definitions that include it.
- Good behavioral coverage should exercise operation creation from `OperationState`, clone options, operand/result mutation, region/successor access, use replacement, property-backed attributes, discardable attributes, printing wrappers, folding hooks, and walk erasure rules.
- Debug builds add assertions for invalid result indexes, missing operand storage, region bounds, and cast/class registration assumptions.
- Changes to storage layout or properties should be tested with operations spanning zero operands/results, more than the inline result count, successors, regions, and non-empty property structs.
