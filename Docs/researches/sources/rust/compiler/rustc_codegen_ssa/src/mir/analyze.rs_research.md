# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/analyze.rs

## Purpose

`mir/analyze.rs` performs MIR analyses needed by SSA codegen. It decides which locals cannot be represented as SSA values and must be allocated in memory, and it reconstructs cleanup funclet structure required by MSVC-style exception handling.

## Important APIs and Data Structures

- `non_ssa_locals` returns a `DenseBitSet<mir::Local>` marking locals that require allocas.
- `LocalKind` classifies each local as `ZST`, `Memory`, `Unused`, or `SSA(DefLocation)`.
- `LocalAnalyzer` is a MIR visitor that updates `LocalKind` based on definitions, uses, projections, drops, borrows, and dominance.
- `CleanupKind` classifies basic blocks as `NotCleanup`, top-level `Funclet`, or `Internal { funclet }`.
- `CleanupKind::funclet_bb` maps a classification to the active funclet block for a given block.
- `cleanup_kinds` computes cleanup classifications for all MIR basic blocks.

## Control Flow

`non_ssa_locals` initializes local classifications from monomorphized layouts: zero-sized types become `ZST`, others start as `Unused`. It marks function arguments as definitions, then visits basic blocks in a traversal order that respects dominance so dominating definitions are seen before uses. At the end, every `LocalKind::Memory` is inserted into the result bitset.

`LocalAnalyzer::define` promotes an unused backend-immediate or scalar-pair local to SSA with its definition location; non-immediate layouts or multiple definitions become memory. `process_place` handles projections: index locals are visited as copies, deref-first projections read the base pointer, mutating projections require memory, and non-mutating projections stay SSA only for supported field/single-variant downcast chains. `visit_local` uses `PlaceContext` to distinguish reads, writes, borrows, drops, calls, retags, and unsupported yield contexts.

`cleanup_kinds` first discovers cleanup landing pads referenced by terminator unwind actions and marks them as funclet roots. It then walks reverse postorder, propagating funclet membership through successors and promoting blocks to separate funclets when multiple funclet parents would otherwise converge.

## Dependencies

The analysis depends on MIR visitor APIs, `DefLocation` dominance checks, MIR basic-block dominators, ABI layout information, `FunctionCx` monomorphization and layout helpers, backend immediate/scalar-pair/ref/drop queries, and MIR terminator/unwind structures.

## Integration Points

MIR codegen uses `non_ssa_locals` to decide whether a local is stored in an alloca or tracked as direct SSA operands. This directly affects place projection lowering, drops, borrow handling, and debug behavior. `cleanup_kinds` feeds exception-handling lowering for targets requiring funclets, particularly MSVC-style unwinding selected by `base.rs` target helpers.

## Risks

The SSA decision is correctness-critical: treating a local as SSA when codegen needs an address breaks borrows, projections, drops, and partial writes. Dominance-sensitive reads from possibly uninitialized locals intentionally force memory; changing traversal order can affect this classification. Projection support must stay aligned with what `FunctionCx::maybe_codegen_consume_direct` can actually lower. Funclet propagation assumes generated cleanup control flow has a tree structure; violations trigger `span_bug!`.

## Test and Build Signals

Signals include MIR/codegen tests for locals with borrows, raw borrows, partial field assignments, enum downcasts, drops, call returns, uninitialized reads in optimized dead paths, and ZST locals. MSVC exception-handling tests with nested cleanups and multiple unwind edges exercise `cleanup_kinds`.
