# Research: sources/rust/compiler/rustc_mir_build/src/builder/scope.rs

## Purpose

This file manages MIR builder lexical scopes and all drop/control-flow cleanup associated with leaving them. It maps THIR/HIR `region::Scope` values to active MIR-building scopes, schedules value drops, storage deaths, and lint-only drop hints, builds deferred drop trees for normal exits, breaks, continues, returns, unwinding, coroutine drop paths, `if let` else paths, tail calls, and experimental `#[const_continue]` paths.

## Important APIs/Data Structures

- `pub(crate) struct Scopes<'tcx>`: active scope stack plus breakable, const-continuable, if-then, unwind, and coroutine drop state.
- `Scope`: one lexical scope with `source_scope`, `region_scope`, scheduled `drops`, moved locals, and cached unwind/coroutine drop-chain entries.
- `DropData`: source info, local, and `DropKind`.
- `pub(crate) enum DropKind`: `Value`, `Storage`, or `ForLint`.
- `BreakableScope<'tcx>`: loop/block return destination plus `break_drops` and optional `continue_drops`.
- `ConstContinuableScope<'tcx>`: `#[loop_match]` state place, arms, built match tree, and const-continue drop tree.
- `IfThenScope`: tracks drops needed on failed `if let` chain/match guard paths.
- `pub(crate) enum BreakableTarget`: `Continue`, `Break`, or `Return`.
- `DropTree`, `DropNode`, `DropNodeKey`, `DropIdx`, and `ROOT_NODE`: deferred, deduplicated drop graph representation.
- `DropTreeBuilder` implementations:
  - `ExitScopes` for normal break/continue/return tree linking.
  - `CoroutineDrop` for suspended coroutine drop paths.
  - `Unwind` for cleanup blocks.
- Builder methods include `in_scope`, `push_scope`, `pop_scope`, `in_breakable_scope`, `in_const_continuable_scope`, `in_if_then_scope`, `break_scope`, `break_const_continuable_scope`, `break_for_else`, `break_for_tail_call`, `schedule_drop`, `schedule_drop_storage_and_value`, `schedule_backwards_incompatible_drop`, `record_operands_moved`, `diverge_from`, `coroutine_drop_cleanup`, `build_drop_and_replace`, `assert`, `clear_match_arm_and_guard_scopes`, and `build_drop_trees`.

## Control Flow

Scope entry and exit are paired through `in_scope`/`push_scope`/`pop_scope`. Entering a scope records the current source scope and region scope. Leaving a scope calls `leave_top_scope`, which prepares unwind/dropline cleanup if needed and emits regular scope-exit drops through `build_scope_drops`.

Drop scheduling appends `DropData` to the matching active scope. `Value` and `ForLint` entries are skipped when the local type does not need drop where applicable; `Storage` drops are rejected for arguments. Adding drops invalidates cached unwind/coroutine drop chains when needed.

Early exits are deferred into `DropTree`s. `break_scope` evaluates the break/return value into its destination, collects all drops in scopes being exited, adds an entry point to the target break/continue tree, and leaves a dummy terminator for later replacement. `in_breakable_scope` lowers those trees once the loop/block body is complete and merges normal and break exits.

`DropTree::build_mir` assigns basic blocks only where necessary, allowing storage-dead and lint hints to share blocks when possible, then emits `Drop`, `StorageDead`, `BackwardIncompatibleDropHint`, and `Goto` nodes. The builder-specific linker determines whether entry points rewrite dummy terminators, set unwind cleanup targets, or attach coroutine drop targets.

Unwind and coroutine cleanup are cached incrementally with `diverge_cleanup_target` and `diverge_dropline_target`. `diverge_from` records cleanup for terminators that can unwind. `build_drop_trees` lowers deferred cleanup trees after the rest of the body is built; coroutine bodies also build suspended-drop and coroutine-drop-unwind trees.

Special paths include `break_for_tail_call`, which emits immediate drops rather than using a drop tree; `break_for_else`, which records drops for failed `if let`/guard paths; `break_const_continuable_scope`, which evaluates a monomorphic constant, resolves a static target arm, updates loop-match state, and builds drops before jumping to the resolved block; and `clear_match_arm_and_guard_scopes`, which removes guard-related drops when match guards are lowered multiple times.

## Dependencies

- MIR data structures from `rustc_middle::mir`, including `BasicBlock`, `Local`, `Place`, `Operand`, `Rvalue`, `TerminatorKind`, `StatementKind`, `SourceInfo`, `SourceScope`, and coroutine/unwind terminators.
- Region scopes from `rustc_middle::middle::region`.
- THIR expressions and match-arm ids from `rustc_middle::thir`.
- Type APIs for `needs_drop`, async-drop detection, const evaluation, and valtrees.
- `rustc_pattern_analysis::rustc::RustcPatCtxt` for static pattern matching in `#[const_continue]`.
- Builder-local types from `crate::builder`: `Builder`, `CFG`, `BlockAnd`, `BlockAndExtension`, `BlockFrame`.
- `BuiltMatchTree` from `super::matches`.
- Diagnostics from `crate::errors` for const-continue failures.

## Integration Points

This file is central to MIR construction. Expression, statement, match, loop, call, coroutine, and control-flow lowering code call into these APIs to enter scopes, schedule drops, record early exits, and attach cleanup. The source-scope helpers (`maybe_new_source_scope`, `new_source_scope`, `source_info`) also connect MIR locations to HIR lint roots. Its output is consumed by borrow checking, drop elaboration, coroutine transformation, coverage instrumentation, debuginfo, and MIR validation.

## Risks

- Drop order is correctness critical. Reordering scheduled drops or building trees incorrectly can change destructor order, leak values, double-drop locals, or create invalid unwind paths.
- Cache invalidation for unwind/coroutine drop chains is subtle; stale caches can omit newly scheduled drops.
- `moved_locals` suppression prevents spurious non-unwind drops but must not disturb unwind cleanup.
- Coroutine handling differs from ordinary functions because storage-dead and async-drop paths matter for coroutine transformation.
- `break_scope` relies on dummy terminators being replaced later; linking failures can leave invalid MIR terminators.
- `break_for_tail_call` intentionally bypasses drop trees and has separate unwind handling for moved tail-call arguments.
- `#[const_continue]` depends on monomorphic const evaluation and static pattern matching; generic or unevaluable values must remain diagnosed instead of producing dynamic jumps.

## Test/Build Signals

- MIR tests involving lexical drops, destructor order, `break`, `continue`, `return`, `if let` chains, match guards, loops, panics/unwind cleanup, tail calls, storage lifetimes, and coroutine drops are primary signals.
- Borrow-check tests that historically caught spurious drops after moved operands are relevant for `record_operands_moved`.
- Coroutine/generator tests with suspension and async drops exercise `coroutine_drops`, dropline cleanup, and storage-dead-on-unwind behavior.
- `#[loop_match]`/`#[const_continue]` tests should cover monomorphic constants, generic constants, unsupported state types, bad targets, and static arm resolution.
- MIR validation can detect leftover dummy terminators, missing cleanup blocks, invalid unwind targets, and illegal drops of arguments.
