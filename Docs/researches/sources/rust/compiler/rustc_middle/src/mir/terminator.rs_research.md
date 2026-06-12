# Research: sources/rust/compiler/rustc_middle/src/mir/terminator.rs

## Purpose

This file implements behavior for MIR terminators and helper types declared in `syntax.rs`. It centralizes branch-target access, unwind access, switch target manipulation, assertion panic metadata, terminator classification, and abstract edge descriptions used by CFG consumers. It is the main API surface for code that needs to inspect or mutate block exits without manually matching every `TerminatorKind` variant.

## Important APIs and Data Structures

- `SwitchTargets` helpers build and inspect switch tables: `new`, `static_if`, `as_static_if`, `otherwise`, `iter`, `all_targets`, `all_targets_mut`, `all_values`, `all_values_mut`, `target_for_value`, `add_target`, and `is_distinct`.
- `SwitchTargetsIter<'a>` yields `(u128, BasicBlock)` pairs for non-fallback switch arms.
- `UnwindAction::cleanup_block` maps cleanup actions to optional basic blocks.
- `UnwindTerminateReason` exposes `as_str`, `as_short_str`, and `lang_item` for panic termination messages and runtime hooks.
- `AssertKind<O>` exposes `is_optional_overflow_check`, `panic_function`, `fmt_assert_args`, and a `Display` implementation for diagnostics and MIR printing.
- `Terminator<'tcx>` wraps `SourceInfo` and `TerminatorKind<'tcx>` and exposes `successors`, `identical_successor`, `successors_mut`, `unwind`, `unwind_mut`, and `edges`.
- `TerminatorKind<'tcx>` exposes `name`, `if_`, `successors`, `successors_mut`, `unwind`, `unwind_mut`, `as_switch`, `as_goto`, and `edges`.
- `TerminatorEdges<'mir, 'tcx>` abstracts CFG shape into `None`, `Single`, `Double`, `AssignOnReturn`, and `SwitchInt`.
- `CallReturnPlaces<'a, 'tcx>` identifies places written by successful `Call`, `Yield`, or `InlineAsm` return edges and provides `for_each`.
- `CallSource::from_hir_call` and `InlineAsmMacro::diverges` are diagnostic/codegen classifiers.

## Control Flow

Switch target construction stores all explicit target blocks followed by the otherwise target. Iteration zips values with non-fallback targets, while all-target access includes the fallback. `target_for_value` linearly searches explicit values and falls back to `otherwise`.

Terminator successor flow is implemented through an opaque `Successors<'a>` iterator constructed by `mk_successors`, so all match arms return the same concrete iterator type without allocation. `TerminatorKind::successors` exhaustively maps each terminator variant into zero, one, two, three, or many successors. It accounts for cleanup unwind edges, async-drop drop-line edges, false edges, inline-asm targets, and switch targets.

`successors_mut` mirrors successor traversal for mutation by invoking a callback on every mutable `BasicBlock` edge. `unwind` and `unwind_mut` expose only variants that carry `UnwindAction`. `edges` produces a richer classification that distinguishes assignment-on-return edges for calls, yields, and inline asm, and switch edges with discriminant context.

Assertion flow maps each `AssertKind` to optional-overflow classification, panic lang items, MIR-printable argument formatting, and diagnostic display strings.

## Dependencies

The file imports MIR declarations through `super::*`. It also depends on `InlineAsmOptions`, `Pu128`, `LangItem`, derive macros, `SmallVec`, and standard formatting/slice iterator facilities. Assertion handling depends on `BinOp`, `CoroutineKind`, and coroutine desugaring categories from the MIR/HIR type universe. Successor uniqueness uses `FxHashSet` from the surrounding prelude/imports exposed by `super::*`.

## Integration Points

`traversal.rs` relies on `Terminator::successors` and `BasicBlockData::mono_successors` to traverse CFGs. `visit.rs` visits terminator payloads but does not replace these successor APIs. MIR transforms use `successors_mut` to rewrite CFG edges, `unwind_mut` to update cleanup behavior, and `edges`/`CallReturnPlaces` when dataflow needs to know which places are assigned on return paths. MIR printing and runtime panic lowering use `AssertKind` formatting and lang-item mapping.

The `TerminatorKind::if_` helper creates boolean branches as `SwitchInt` over value `0`, integrating with the same switch representation used for all integer dispatch.

## Risks

- Successor APIs must stay in sync with every `TerminatorKind` variant. Missing a new edge kind can break CFG traversals, dataflow, and transformation correctness.
- `TerminatorEdges::edges` has a FIXME noting that async drop may need a three-edge representation beyond the current `Double` abstraction.
- `SwitchTargets::add_target` panics on duplicate values; callers must preserve switch-table uniqueness.
- `SwitchTargets` exposes mutable slices of values and targets, so callers can violate the values/targets length and uniqueness invariants.
- `AssertKind::Display` contains `todo!()` arms for async generator resume cases, so formatting those variants can panic.
- Panic lang-item mapping and formatted messages are documented as needing synchronization with runtime panic implementations.

## Test and Build Signals

No tests are defined in this file. Build signals come from exhaustive matches over terminator and assert variants, exact-size iterator implementation for `SwitchTargetsIter`, and type checking of the `impl Trait` successor iterator. Behavioral validation depends on MIR CFG tests, MIR optimization tests, borrow-check tests using false edges/unwinds, panic/assert codegen tests, inline asm tests, and coroutine/drop tests that exercise special successor forms.
