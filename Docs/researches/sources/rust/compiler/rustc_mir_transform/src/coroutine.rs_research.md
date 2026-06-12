# Research: sources/rust/compiler/rustc_mir_transform/src/coroutine.rs

## Purpose
This file implements the main coroutine state-machine transform. It converts MIR containing `Yield` terminators into resume/poll bodies, computes the coroutine layout, remaps locals live across suspension points into coroutine fields, and creates the associated drop bodies.

## Important APIs/data structures
The main pass is `StateTransform`. Key internal structures include `SuspensionPoint`, `TransformVisitor`, `LivenessInfo`, `CoroutineSavedLocals`, `StorageConflictVisitor`, and `EnsureCoroutineFieldAssignmentsNeverAlias`. It produces and stores `CoroutineLayout`, uses reserved coroutine state variants for unresumed/returned/poisoned states, and uses lang items such as `Poll`, `Option`, `CoroutineState`, `Pin`, `GetContext`, and panic messages for invalid resumes.

## Control flow
`run_pass` exits for non-coroutine bodies. For coroutine bodies it determines the old yield/return types, coroutine kind, discriminant type, and new return type (`Poll`, `Option`, `Poll<Option<_>>`, or `CoroutineState`). Async contexts have `ResumeTy` and `get_context` calls rewritten to `&mut Context<'_>`, and async drops may be expanded. Liveness/dataflow computes locals saved across suspension points and storage conflicts, then `compute_layout` builds the field layout and local remap. `TransformVisitor` rewrites returns and yields into state assignments and returns, records suspension points, and replaces saved locals with coroutine-field places. The pass saves arguments into fields, updates coroutine metadata, inserts and elaborates a clean drop for upvars, generates sync or async drop shims, then builds the resume/poll switch and rewrites the self argument to `&mut Self` or `Pin<&mut Self>`.

## Dependencies
The transform depends on MIR visitor/mutation infrastructure, MIR dataflow (`MaybeStorageLive`, `MaybeBorrowedLocals`, `MaybeRequiresStorage`, `MaybeLiveLocals`), coroutine type arguments, HIR coroutine kind and movability, trait obligation checking for sized fields, linting for `must_not_suspend`, drop helper functions in `coroutine/drop.rs`, by-move helper export, deref separation, unwind cleanup, and simplification.

## Integration points
It is a required MIR pass and is central to async functions, generators, async generators, and user coroutines. It feeds `body.coroutine` with the layout and generated drop shims, invokes `AbortUnwindingCalls` on generated bodies, and exposes `mir_coroutine_witnesses` for witness layout computation. It also interacts with coverage/debug info through field names and variant source info.

## Risks
The transform is highly sensitive to liveness and storage conflict correctness, because non-conflicting saved locals may share layout storage. Incorrect remapping can create aliasing assignments, invalid field projections, or wrong drop behavior. Async context and async-drop expansion must preserve `Context` movement and pending/ready semantics. Unwind poisoning must redirect all relevant unwind paths so resumed-after-panic diagnostics and drop behavior remain sound.

## Test/build signals
Signals include MIR validation with `validate_mir`, async/await tests, generators and async generators, movable versus immovable coroutines, borrows across suspension, `#[must_not_suspend]` lints, scalable-vector errors, async drops, panic/unwind paths, resumed-after-return/panic diagnostics, and generated drop shim MIR dumps. Layout-sensitive tests should watch coroutine field ordering, storage conflicts, and debug field names.
