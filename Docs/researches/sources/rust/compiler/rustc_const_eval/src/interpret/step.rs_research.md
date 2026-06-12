# Research: sources/rust/compiler/rustc_const_eval/src/interpret/step.rs

## Purpose

`step.rs` implements one-step MIR interpreter execution. It evaluates statements, rvalues, aggregate/repeat construction, function-call operands and arguments, and terminators, updating the current frame location or stack as execution progresses.

This file is the main dispatcher that connects MIR syntax to the value, place, memory, operator, stack, call, and machine-hook layers.

## Important APIs/Data Structures

- `InterpCx::step` is the primary execution entry point; it returns whether execution can continue.
- `eval_statement` handles MIR `StatementKind`.
- `eval_rvalue_into_place` handles MIR `Rvalue` directly into a destination `PlaceTy`.
- `write_aggregate` and `write_repeat` implement aggregate and array repeat rvalues.
- `eval_fn_call_argument` and `eval_callee_and_args` prepare function-call operands, argument passing, ABI data, and caller-location metadata.
- `eval_terminator` handles MIR `TerminatorKind`.
- Internal `EvaluatedCalleeAndArgs` bundles callee value, evaluated arguments, normalized function signature, ABI, and `#[track_caller]` status.

## Control Flow

`step` first checks for an empty stack. If the current frame is in a non-location unwinding state, it continues unwinding by returning from the frame. Otherwise it executes the next statement in the current basic block, advances `statement_index`, and asserts the statement did not unexpectedly switch frames. Once statements are exhausted, it runs `Machine::before_terminator`, evaluates the terminator, and leaves frame/block movement to terminator logic.

`eval_statement` dispatches assignments, discriminant writes, storage live/dead, non-diverging intrinsics, place mentions, const-eval counters, and no-op metadata statements. It deliberately ignores borrow-checker-only and coverage statements.

`eval_rvalue_into_place` evaluates the destination place first, then handles rvalue kinds. It writes thread-local references, copies uses with retag mode, evaluates binary/unary operations as immediates, constructs aggregates and repeats, creates references/raw pointers with allocation forcing and retagging, casts, reads discriminants, and handles unsafe binder wrapping as a transmute-like copy.

`write_aggregate` projects the destination variant/fields, copies each operand without immediate validation, writes the discriminant, then validates and resets padding for the whole aggregate when the machine requires validity. Raw pointer aggregate construction is special-cased into an immediate pointer plus metadata.

Function-call preparation evaluates the callee, detects whether move arguments and the destination are syntactically disjoint, evaluates arguments as copy or in-place `FnArg`, normalizes the function signature, computes extra variadic argument types, resolves `FnPtr` or `FnDef` callees, and obtains function ABI.

`eval_terminator` dispatches returns, gotos, switch-int comparisons, calls, tail calls, drops, asserts, unwind termination/resume, unreachable, eliminated MIR constructs, and inline assembly. Calls and tail calls delegate to call-module helpers after evaluating callee/args and destination.

## Dependencies

- Depends on `operand.rs` for operand evaluation and immediate reads.
- Depends on `place.rs` for destination evaluation, copying, writing, reference/raw-pointer construction, and allocation forcing.
- Depends on `operator.rs` for unary/binary operation evaluation.
- Depends on `projection.rs` for field and destination projection.
- Depends on `stack.rs` for frame locations, storage live/dead, and return/unwind behavior.
- Depends on call, cast, discriminant, intrinsic, validity, and machine modules through `InterpCx` methods and `Machine` hooks.
- Uses MIR statement/rvalue/terminator definitions, function ABI queries, `Instance` resolution, and `FnArg` passing structures.

## Integration Points

- The main interpreter loop repeatedly calls `step`; call and return helpers manipulate the stack underneath it.
- `Machine` hooks are consulted for runtime checks, retag modes, before-terminator events, assert panic behavior, unwind termination, const-eval counters, optional overflow-check ignoring, thread-local pointers, and pointer retagging.
- Memory and place layers are exercised by every assignment, aggregate write, repeat copy, borrow, raw pointer, call destination, and drop place.
- Terminator handling integrates with panic/unwind semantics by using `UnwindAction`, cleanup blocks, and `return_from_current_stack_frame`.

## Risks

- `step` assumes statements do not change the current frame; violating that invariant corrupts program-counter advancement.
- Move-argument alias detection is syntactic and conservative. Incorrectly classifying overlapping in-place moves as disjoint would miss aliasing issues; overly conservative classification forces more allocations.
- Retagging is spread across reference creation, raw pointer creation, and copy-with-retag mode. Skipping retags when validation is disabled would change aliasing/provenance behavior.
- `write_aggregate` performs field copies without validation and relies on final whole-value validation; machine validity policy changes affect this path.
- `SwitchInt` uses `binary_op(Eq)` so pointer comparisons depend on operator/machine pointer semantics.
- Terminators that should have been removed by MIR passes are `span_bug!`; seeing them at runtime indicates an upstream MIR pipeline issue.

## Test/Build Signals

- Execution tests should cover assignment, storage liveness, binary/unary ops, aggregates, repeat arrays, references, raw pointers, casts, discriminants, switch-int, calls, tail calls, drops, asserts, returns, and unwinding.
- Miri/CTFE tests should stress retagging with and without validity enforcement, in-place move arguments, aliasing with return destinations, optional overflow assertions, and unsupported inline assembly.
- Debug assertions catch no-progress calls, unexpected frame changes during statement execution, invalid tail-call stack behavior, and result-layout mismatches for operators.
