# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/lower.rs

## Purpose

This file lowers typed HIR bodies into rust-analyzer's polymorphic MIR. It owns the main `MirLowerCtx`, expression lowering, block and loop control-flow construction, locals/drop-scope management, constant/literal operands, call terminators, closure body lowering, and the salsa query entry points for MIR bodies.

The result is not monomorphized; generic arguments, aliases, unevaluated constants, and closure substitutions can remain for later monomorphization and evaluation.

## Important APIs/Data Structures

- `MirLowerCtx` carries the mutable MIR under construction plus owner, expression store, inference results, resolver, trait environment, default solver values, loop stacks, drop scopes, and inference context.
- `MirLowerError` is the shared lowering error type, with variants for unsupported HIR, inference errors, unresolved symbols, layout failures, loop misuse, generic argument gaps, and implementation bugs.
- `LoopBlocks`, `DropScope`, and `DropScopeToken` track loop targets and structured cleanup.
- Public query functions: `mir_body_query`, `mir_body_for_closure_query`, `lower_body_to_mir`, and `lower_to_mir_with_store`.
- Core lowering helpers include `lower_expr_to_place`, `lower_expr_to_some_operand`, `lower_call_and_args`, `lower_block_to_place`, `lower_params_and_bindings`, `lower_const_to_operand`, and `emit_drop_and_storage_dead_for_scope`.

## Control Flow

Lowering starts by building a `MirLowerCtx` with a start block, empty locals, a root drop scope, the body resolver, and a next-solver inference context. `lower_to_mir_with_store` rejects erroneous inference, allocates local 0 as the return slot, creates parameter and binding locals, lowers parameter patterns, lowers the root expression into the return slot, emits final drops, and terminates with `Return`.

Expression lowering is mostly a large match over HIR `Expr`. It constructs branch blocks for `if`, `let`, `match`, logic operators, loops, breaks, continues, and returns; emits `Call` terminators for function/method calls; emits aggregate rvalues for tuples, arrays, records, enum variants, ranges, and closures; handles refs, casts, unary/binary operations, boxes, literals, assignments, and path constants; and returns `None` when control flow diverges.

Drop scopes are pushed for blocks and statements. Normal scope exit emits reverse-order `Drop` terminators for non-copy locals followed by `StorageDead`; diverging paths use `pop_assume_dropped`; `return`, `break`, and `continue` use `drop_until_scope` to run the right cleanup prefix.

Closure lowering creates MIR for closure call bodies, builds a synthetic closure receiver local, extracts captured fields into locals, rewrites upvar places to those locals, filters binding maps to closure-owned bindings, and records nested closures for pretty-printing and later queries.

## Dependencies

- HIR body and expression structures from `hir_def`.
- Type inference, adjustments, method/field/variant resolution, closure capture analysis, and inhabitedness from `hir-ty`.
- MIR data structures such as `MirBody`, `BasicBlock`, `Place`, `Rvalue`, `Operand`, `TerminatorKind`, `ProjectionStore`, and aggregate kinds.
- Next-solver types and interner APIs for `Ty`, `Const`, `GenericArgs`, `ParamEnv`, `Region`, `UnevaluatedConst`, and type queries.
- Layout and const-eval queries for literal byte widths, discriminants, and constant operands.
- Submodules `as_place` and `pattern_matching` implement lvalue and pattern-specific lowering.

## Integration Points

- `db.mir_body` and `db.mir_body_for_closure` are tracked salsa query outputs consumed by borrow checking, MIR pretty-printing, monomorphization, const evaluation, and interpretation.
- `MirLowerError::pretty_print` integrates lowering failures with diagnostic text and HIR pretty-printers.
- Closure lowering integrates HIR capture analysis with MIR upvar locals and `InternedClosureId`.
- Method resolution and lang-item lookup feed call construction for overloaded operations, deref, indexing, and trait methods.
- Drop and storage statements provide the lifetime model that borrow checking and interpretation consume.

## Risks

- The file explicitly does not support several HIR constructs: inline asm, `offset_of`, const blocks, `await`, `yield`, `yeet`, tail calls, generators/coroutines beyond closures, empty record spread, and some union/unsized cases.
- Lowering depends heavily on complete and consistent inference; it returns `HasErrors` when inference is already erroneous, but recovery paths still exist.
- Drop-scope correctness is delicate because missing a pop, popping too early, or misusing diverging paths changes destructor behavior.
- Closure upvar rewriting relies on matching HIR capture projections to MIR projections; mismatches become `UnresolvedUpvar`.
- Literal lowering uses target layout and raw byte construction, so data-layout errors affect generated constants.
- Some implementation bugs are converted to `ImplementationError` instead of panics, which keeps queries resilient but can hide deeper invariants.

## Test/Build Signals

- `mir/lower/tests.rs` directly exercises `db.mir_body` and borrow checking on regression fixtures.
- MIR interpreter tests indirectly validate lowering through execution.
- Pretty-printer output can be used to inspect produced control-flow blocks, locals, and terminators.
- Query cycle handlers return `MirLowerError::Loop`, giving a clear signal for recursive MIR construction.
- Any change to drop, closure, pattern, or call lowering should be checked against borrowck and interpreter regression tests.
