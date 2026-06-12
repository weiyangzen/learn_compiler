# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir.rs

## Purpose

`mir.rs` defines rust-analyzer's Mid-level Intermediate Representation data model and re-exports MIR lowering, evaluation, borrow checking, pretty printing support, and monomorphization entry points. The file is mostly structural: it describes locals, operands, places, projections, rvalues, statements, terminators, basic blocks, bodies, and helper traversal utilities.

## Important APIs/Data Structures

- Re-exports include `lower_body_to_mir`, `mir_body_query`, closure MIR queries, monomorphized MIR queries, `borrowck_query`, `Evaluator`, `interpret_mir`, and const/debug rendering helpers.
- `BasicBlockId` and `LocalId` are arena indexes; local `_0` is reserved as the return slot by `return_slot`.
- `Local` stores a `StoredTy`.
- `Operand` and `OperandKind` represent copies, moves, constants, allocations, statics, and helper constructors for concrete constants and function operands.
- `ProjectionElem`, `ProjectionStore`, `ProjectionId`, and `Place` represent interned place projections such as deref, fields, closure fields, indexes, subslices, and opaque casts.
- `AggregateKind`, `SwitchTargets`, `Terminator`, and `TerminatorKind` model aggregate construction and MIR control flow.
- `BorrowKind` and `MutBorrowKind` model shared, shallow, mutable, closure-capture, default, and two-phase borrows.
- `UnOp`, `BinOp`, `CastKind`, and `Rvalue` model MIR computations.
- `StatementKind`, `Statement`, `BasicBlock`, `MirBody`, and `MirSpan` define executable MIR body structure and source mapping.

## Control Flow

MIR bodies are a graph of `BasicBlock`s stored in an arena and entered through `start_block`. Each block owns a sequence of `Statement`s and an optional construction-time `Terminator`. Terminators encode graph edges through direct targets, switch target tables, call return/cleanup targets, unwind paths, coroutine yield/drop flow, assertions, false edges, and false unwind edges.

Places start from a local and an interned projection id. Projection operations can be extended through `ProjectionId::project` and typed through `ProjectionElem::projected_ty`, which normalizes alias bases and computes field, tuple, closure, deref, index, and subslice result types. `ProjectionStore` interns projection slices so places can share compact projection ids.

`MirBody::walk_places` traverses all places inside statements, rvalues, operands, and terminators, passing each mutable place plus the projection store to a caller callback. This provides a central rewrite hook for passes that need to remap or inspect place uses and definitions. `MirBody::shrink_to_fit` compacts arenas, maps, vectors, and the projection store after construction or transformations.

## Dependencies

The file depends on `hir_def` ids and HIR operators, `la_arena` arenas and maps, `rustc_ast_ir::Mutability`, `next_solver` stored types/consts/allocations/generic args and inference utilities, const evaluation helpers, display infrastructure, closure analysis place data, and sibling MIR modules: `borrowck`, `eval`, `lower`, `monomorphization`, and `pretty`.

## Integration Points

Lowering modules produce `MirBody` values from inferred HIR bodies. Borrow checking consumes the same place, borrow, statement, and control-flow structures. The evaluator/interpreter consumes operands, rvalues, allocations, and terminators. Monomorphization rewrites generic MIR bodies for concrete substitutions. Pretty printing and display use the shared structure for diagnostics and debugging.

## Risks

Many semantics are intentionally documented as unresolved or inherited from rustc/Miri, especially operand loading, moves, drops, calls, references, raw pointers, discriminants, and coroutine behavior. `SwitchTargets` relies on the invariant that `targets.len() == values.len() + 1`. Projection typing contains `never!` fallback paths for invalid MIR, so malformed lowering can silently become error types after logging. Several rustc MIR variants are represented as `Infallible` placeholders or commented out, which limits parity with rustc MIR. Place traversal must stay synchronized with every operand-bearing rvalue and terminator variant or later passes will miss uses.

## Test/Build Signals

Signals include MIR lowering tests for locals, projections, aggregates, calls, drops, matches/switches, borrows, closures, arrays/slices/subslices, coroutines, and storage statements; borrowck tests that rely on `BorrowKind` and place parent/projection behavior; MIR eval tests for operands, constants, allocations, binary/unary operations, casts, calls, and control flow; monomorphization tests for generic bodies; and pretty-print snapshots that expose structural regressions. A successful `hir-ty` build validates the re-exported MIR modules against this shared data model.
