# Research: sources/llvm-project/mlir/include/mlir/IR/Builders.h

## Purpose
`Builders.h` declares MLIR's common construction helpers. `Builder` creates context-owned immutable IR objects such as types, attributes, locations, affine expressions, and affine maps. `OpBuilder` extends it with insertion-point state for creating, inserting, folding, and cloning operations and blocks. `ImplicitLocOpBuilder` adds a current `Location` so clients can construct operations and diagnostics without repeating the location argument.

## Important APIs/Data Structures
`Builder` owns only an `MLIRContext *` and exposes typed factories for builtin float, integer, index, function, graph, tuple, none, dense array, dense elements, affine map, and array attributes. The templated `getType<Ty>` and `getAttr<Attr>` forward to the static `get` routines of concrete storage objects.

`OpBuilder::InsertPoint` captures a `Block *` plus `Block::iterator`; `InsertionGuard` restores a saved insertion point by RAII. `OpBuilder::ListenerBase` and `Listener` provide event hooks for inserted operations and blocks. Operation APIs include raw `create(OperationState)`, named operation `create`, typed `create` through generated `OpTy::create`, eager `createOrFold`, `tryFold`, deep `clone`, `cloneWithoutRegions`, and `cloneRegionBefore`.

`ImplicitLocOpBuilder` forwards the same creation and folding APIs while storing `curLoc`, and also exposes `emitError`, `emitWarning`, and `emitRemark`.

## Control Flow
Clients normally construct a builder from a context, region, block, operation, or explicit insertion iterator. Insertion-point setters update the current block and iterator. Operation creation builds an `OperationState`, creates an operation, and inserts it at the current point. Typed creation first verifies the operation is registered in the current context through `getCheckRegisteredInfo`.

`createOrFold` constructs an operation, inserts it without notifying the listener too early, invokes `tryFold`, erases the op if folding replaced it with values, otherwise returns operation results and notifies the listener. Clone APIs insert copied operations and update an `IRMapping` where needed.

## Dependencies
This header depends on `mlir/IR/OpDefinition.h`, `llvm/Support/Compiler.h`, and many forward-declared MLIR IR classes. Its implementation depends on core operation, block, region, value, attribute, type, affine, diagnostic, and folding facilities supplied by other MLIR IR headers and source files.

## Integration Points
Most dialect builders, parser actions, canonicalization helpers, conversion passes, and rewrite utilities use `OpBuilder` or subclasses. The listener hook is an integration point for rewriters and tools that track insertion. The registration check ties typed builders to dialect loading in `MLIRContext`. `ImplicitLocOpBuilder` integrates with diagnostics and pass utilities that carry one dominant source location.

## Risks
Insertion-point state can become invalid if a block or operation is erased while the builder still points into it. Creating a typed op without loading its dialect aborts with a fatal error. `createOrFold` is opportunistic and does not replace canonicalization fixed points. Listener ordering matters: premature notifications can expose transient operations. `InsertionGuard` movement is intentionally one-way; copying is disabled.

## Test/Build Signals
Build signals include successful compilation of users of `OpBuilder`, generated op builders, and folding code. Runtime tests should cover insertion before/after ops and values, empty insertion points, block creation argument locations, listener notifications for insertion and movement, typed creation when a dialect is unloaded, eager folding for zero-, one-, and multi-result ops, and clone/remap behavior across nested regions.
