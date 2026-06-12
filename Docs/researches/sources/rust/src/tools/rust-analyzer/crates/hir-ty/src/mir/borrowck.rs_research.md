# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/borrowck.rs

## Purpose

`borrowck.rs` implements rust-analyzer's MIR-level borrow-checking support for diagnostics, especially mutability analysis such as `unused_mut`. The file explicitly describes itself as an ad hoc implementation rather than a full Rust borrow checker. It derives diagnostic facts from MIR bodies: whether locals require `mut`, where non-`Copy` values are moved through references, where partial moves happen, and where borrow regions originate.

## Important APIs and Data Structures

- `BorrowckResult` is the per-MIR-body output. It stores the owner body or closure, `mutability_of_locals`, `moved_out_of_ref`, `partially_moved`, and `borrow_regions`.
- `MutabilityReason` classifies each local as `Unused`, `Not`, or `Mut { spans }`, preserving MIR spans that justify mutability.
- `MovedOutOfRef`, `PartiallyMoved`, and `BorrowRegion` are diagnostic records carrying stored types, spans, locals, borrow kinds, and borrow sites.
- `borrowck_query` is the tracked salsa query that runs borrow checking for the main body and nested closures.
- `all_mir_bodies` walks the root MIR body plus closure MIR bodies and merges child closure effects back into the parent where captured locals map to parent bindings.
- `ProjectionCase` and `place_case` classify a MIR place as direct local assignment, direct part assignment, or indirect/deref assignment.
- `ever_initialized_map` computes a per-basic-block map for whether each local may already have been initialized before the block starts.

## Control Flow

`borrowck_query` builds a `DbInterner`, trait environment, and borrowck typing mode, then calls `all_mir_bodies`. Each body is analyzed independently with `mutability_of_locals`, `moved_out_of_ref`, `partially_moved`, and `borrow_regions`. After child closures are processed, captured locals without deref projections propagate mutability needs back to the parent local.

`moved_out_of_ref` and `partially_moved` scan every statement and terminator operand. They project the operand type through the place projection list, query whether the resulting type is `Copy`, skip lifetime-error types, and record spans for non-`Copy` moves/copies. `moved_out_of_ref` adds the extra condition that the projection dereferenced a reference.

`borrow_regions` records `Rvalue::Ref` assignments, grouped by borrowed local, appending spans for repeated borrow sites.

`mutability_of_locals` first builds the `ever_initialized_map`. It then walks each block and marks locals mutable when a direct assignment overwrites a previously initialized local, a partial direct place is assigned, or a local is mutably borrowed directly. Reads and indirect writes mark locals as used rather than mutable. Calls also mark function and argument operands as used and treat direct destination overwrites as mutability evidence.

## Dependencies

The file depends on MIR data types from the parent `mir` module, including `MirBody`, `Place`, `ProjectionElem`, `Rvalue`, `StatementKind`, and `TerminatorKind`. It uses `HirDatabase` queries for MIR bodies, closure bodies, trait environment, modules, and cancellation checks. Type reasoning goes through the next-solver `InferCtxt`, `ParamEnv`, `Ty`, and `TypingMode`. Closure capture merging depends on `closure_analysis::ProjectionKind` and MIR `upvar_locals`/`binding_locals` maps.

## Integration Points

`borrowck_query` is a salsa query consumed by rust-analyzer diagnostics that need MIR-derived borrow facts. `BorrowckResult::mir_body` maps a result back to the corresponding root or closure MIR body. The output integrates with diagnostic span rendering through `MirSpan` and stored types through `StoredTy`. Closure merging is the main cross-body integration point: child mutability can force the parent binding to be mutable when a capture is by place rather than through deref.

## Risks

This is intentionally not a full borrow checker, so its results should not be treated as authoritative Rust soundness checks. The mutability analysis is conservative in some places, especially partial initialization, closure span propagation, and unsupported MIR terminators. `ever_initialized_map` ignores uninit/drop semantics except `StorageDead`, so changes in MIR lowering can affect false positives or false negatives. Projection classification treats non-ADT deref as indirect and `Box<T>`-like ADT deref as direct, which is sensitive to type/layout assumptions. Child closure spans are currently dropped when propagated to parents.

## Test and Build Signals

Build signals are successful compilation of `hir-ty` with this query and all referenced MIR variants. Useful test signals include diagnostics for `unused_mut`, mutable captures in closures, reassignment after initialization, direct field/tuple/slice updates, mut borrows, moving non-`Copy` values out of references, and partial moves. Regression tests should cover nested closures, deref captures that must not propagate as direct parent mutation, and MIR bodies containing calls, switches, drops, and storage lifetime statements.
