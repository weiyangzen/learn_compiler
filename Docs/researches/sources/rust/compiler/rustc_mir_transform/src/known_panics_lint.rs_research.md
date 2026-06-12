# Research: sources/rust/compiler/rustc_mir_transform/src/known_panics_lint.rs

## Purpose
`known_panics_lint.rs` implements `KnownPanicsLint`, a MIR lint that uses lightweight const propagation to report operations known to panic, including arithmetic overflow, division or remainder by zero, and bounds-check failures.

## Important APIs/Data Structures
- `KnownPanicsLint` implements `crate::MirLint` and runs on function-like bodies and associated constants.
- `ConstPropagator` is a MIR `Visitor` with an `InterpCx<DummyMachine>`, worklist traversal, per-local const state, propagation eligibility, and visited block tracking.
- `Value::{Immediate, Aggregate, Uninit}` represents propagated local values, including simple field/index projection for aggregates.
- `ConstPropMode::{FullConstProp, OnlyInsideOwnBlock, NoPropagation}` constrains propagation per local.
- `CanConstProp` pre-scans MIR to reject locals with unsuitable layout, unions, excessive size, unsafe uses, borrows, or multiple assignments.
- `MAX_ALLOC_LIMIT` limits local allocation modeled by the lint to 1024 bytes.

## Control Flow
`run_lint` exits early for tainted bodies, non-function-like/non-associated-const definitions, and coroutines. Otherwise it constructs `ConstPropagator` with post-analysis typing and walks from `START_BLOCK` using a worklist. When a `SwitchInt` discriminant is known, traversal follows only the selected target; otherwise all successors are queued.

During visits, constants and operands are evaluated through the interpreter. Assignments first run `check_rvalue` for lint-only checks, then attempt to evaluate and store the new value. Failed evaluation clears the destination local so stale constants do not propagate. Assertions are checked separately: if the condition is known to disagree with the expected value, the lint reports unconditional panic after formatting known operands where possible.

## Dependencies
- `rustc_const_eval::interpret` and `DummyMachine` for immediate evaluation, arithmetic, casts, discriminants, and scalar reading.
- MIR visitor APIs and MIR rvalue/terminator forms from `rustc_middle::mir`.
- `AssertLint` and `AssertLintKind` from `crate::errors` for diagnostic payloads.
- Layout traits from `rustc_middle::ty::layout` and `HasDataLayout` for size/layout decisions.
- `DenseBitSet`, `IndexVec`, and Fx collections for local propagation metadata.

## Integration Points
- Declared in `lib.rs` as `mod known_panics_lint : KnownPanicsLint`.
- Wrapped with `Lint(...)` in `run_runtime_lowering_passes`, after drop elaboration and coroutine state transform.
- Uses `source_info.scope.lint_root` to emit node-span lints at the correct HIR lint root.
- Complements MIR assertion generation: it reports some overflow operations even when runtime overflow checks are disabled.

## Risks
- Const propagation is intentionally local and approximate; it may miss panics when values are not propagated.
- Taking references, raw pointers, thread-local refs, unsized values, unions, large locals, and unsupported casts force propagation to stop.
- The pass manually normalizes constants because it runs before fully optimized MIR.
- `OnlyInsideOwnBlock` must be cleared at block boundaries to avoid cross-block facts for repeatedly assigned locals.
- Formatting interpreter errors is asserted against because unexpected formatted errors imply expensive allocation paths.

## Test/Build Signals
- UI lint tests should cover unconditional panic and arithmetic overflow diagnostics for constants in MIR.
- Tests should verify release-mode arithmetic overflow lints where debug-only asserts are absent.
- Coroutine and tainted-body cases should not emit this lint.
- Debug assertions verify non-propagated locals are really cleared except for ZSTs.
- MIR traversal should still visit all successors when switch discriminants cannot be evaluated.
