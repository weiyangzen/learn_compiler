# Research: sources/rust/compiler/rustc_middle/src/mir/mod.rs

## Purpose

`mod.rs` is the main MIR data model and module facade for `rustc_middle`. It declares and re-exports MIR submodules, defines `Body`, locals, basic blocks, source scopes, debug info, custom MIR phase data, and utility methods used by analysis, optimization, diagnostics, and codegen.

## Important APIs and Data Structures

- Module exports include `BasicBlocks`, constants, statements, syntax, terminators, interpretation, pretty-printing, graphviz, traversal, and visitors.
- `MirPhase` methods provide phase names and phase indices used for dumping.
- `MirSource`, `CoroutineInfo`, and `MentionedItem` describe where a body came from and what coroutine or monomorphization-sensitive data it carries.
- `Body<'tcx>` stores CFG blocks, phase/pass state, source scopes, coroutine info, local declarations, type annotations, arguments, debug info, required constants, mentioned items, polymorphism flags, coverage data, and error tainting.
- `ClearCrossCrate<T>` models data erased when encoding cross-crate metadata.
- `Local`, `LocalDecl`, `LocalInfo`, `BindingForm`, and `VarDebugInfo` describe MIR local storage and user-visible variables.
- `BasicBlock`, `BasicBlockData`, `SourceScope`, `SourceScopeData`, `UserTypeProjections`, `Promoted`, `Location`, and `DefLocation` provide CFG and source mapping primitives.
- `find_self_call` recognizes method calls that use a given local as receiver.

## Control Flow

`Body::new` builds a complete body, verifies that locals include the return place and arguments, initializes phase state, and computes `is_polymorphic`. Body methods provide structured access to basic blocks, typing environments, local categories, argument/local iterators, source information, return type, coroutine fields, and required-const/mentioned-item one-time setters.

CFG access flows through indexed `BasicBlock` and `Location` values. `BasicBlockData::mono_successors` optionally recognizes monomorphic constant `SwitchInt` patterns before falling back to terminator successors. Statement retention preserves debug info by moving removed statements' debuginfo onto the next retained statement or the block tail. `Location` provides predecessor and dominance helpers over basic-block predecessor and dominator data.

## Dependencies

The file depends on rustc indexing, HIR definitions, spans, ABI indices, error guarantees, graph dominators, Polonius `Atom`, serialization, type folding/visiting derives, tracing, MIR interpret scalars/ranges, and many `crate::ty` APIs. It also depends on sibling MIR modules for syntax, statements, terminators, constants, pretty printing, graphviz, and traversal.

## Integration Points

Most compiler MIR consumers use these types directly or through the re-exports. Borrow checking, const evaluation, MIR transforms, codegen, debuginfo, coverage instrumentation, graphviz dumping, and pretty-printing all depend on `Body`, locals, locations, source scopes, and terminators having stable semantics. `query.rs` extends this module with query result structures and is re-exported here.

## Risks

Many invariants are encoded by indexing conventions rather than types: `RETURN_PLACE` is local zero, arguments start at one, terminators should only be `None` during construction or specific transforms, and required constants/mentioned items are set once. Cross-crate encoding can clear diagnostic-only data, so users must not rely on `ClearCrossCrate::Set` for imported MIR. `is_polymorphic` is intentionally not updated after optimization because const-evaluatability must not depend on optimization results.

## Test and Build Signals

Signals include rustc build success, MIR transform and borrow-check tests, pretty/graphviz dump stability, coverage tests, coroutine lowering tests, and incremental/cross-crate metadata tests. The 64-bit size assertions for core MIR nodes are performance signals and should be reviewed if data structures grow.
