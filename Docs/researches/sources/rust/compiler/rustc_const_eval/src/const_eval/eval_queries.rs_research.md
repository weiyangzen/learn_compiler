# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/eval_queries.rs

## Purpose
This file implements rustc query providers and helpers for evaluating constants/statics into allocations or `ConstValue`s. It creates CTFE interpreter contexts, runs MIR or trivial constants, interns final allocations, validates final values, and reports evaluation/validation errors.

## Important APIs/Data Structures
- `setup_for_eval` selects `InternKind` and allocates the return place.
- `eval_body_using_ecx` pushes a raw global frame and runs the interpreter loop.
- `eval_trivial_const_using_ecx` handles constants available as `ConstValue`.
- `intern_and_validate` interns recursively, validates final memory, and maps interning errors to diagnostics.
- `mk_eval_cx_to_read_const_val` and `mk_eval_cx_for_const_val` build read-only inspection contexts.
- `op_to_const` normalizes an interpreter operand to MIR `ConstValue`.
- Query providers: `eval_to_const_value_raw_provider`, `eval_static_initializer_provider`, `eval_to_allocation_raw_provider`.
- `InterpretationResult` abstracts the requested query output.

## Control Flow
Evaluation starts by creating a `CompileTimeMachine` with mutable-global access allowed only for statics and alignment checking enabled for real evaluation. A trivial constant is copied into the allocated return place, otherwise MIR is loaded, a frame is pushed, and `ecx.step()` runs until completion or Ctrl-C interruption. The final place is interned, validated with `const_validate_mplace`, and converted into the query result. Allocation-query results can later be converted into `ConstValue` by `turn_into_const_value` and `op_to_const`.

## Dependencies
The file depends on `CompileTimeMachine`, interpreter frame/operand/memory APIs, `GlobalId`, `InternKind`, `InternError`, validation modes, `ConstAlloc`, `ConstValue`, rustc query typing environments, `CTRL_C_RECEIVED`, and diagnostics from `errors.rs`.

## Integration Points
These functions are installed as query providers elsewhere and feed `eval_to_allocation_raw`, `eval_to_const_value_raw`, `eval_static_initializer`, valtree conversion, pattern matching, and diagnostic destructuring. `machine.rs` supplies execution semantics, and `error.rs` supplies reporting.

## Risks
The static-vs-const mutable-global distinction is a soundness boundary. `op_to_const` has strict invariants around scalar vs indirect constants and only permits scalar pairs for slice references at allocation offset zero. Validation is intentionally run before some interning errors are reported to get better diagnostics; reordering can degrade or change emitted errors. Debug assertions require PostAnalysis typing mode.

## Test/Build Signals
Signals include const/static evaluation UI tests, promoted validation, `ConstValue::Scalar` normalization, static initializer cycles, final dangling/mutable/partial pointers, Ctrl-C/resource exhaustion paths, and query-mode assertions in debug builds.
