# Research: sources/rust/compiler/rustc_middle/src/mir/interpret/error.rs

## Purpose

`error.rs` defines the MIR interpreter's error taxonomy and result wrapper. It separates already-reported query failures, unsupported interpreter operations, invalid MIR/program states, undefined behavior, resource exhaustion, and machine-specific stop conditions. It also exports the `err_*` and `throw_*` macros used throughout const evaluation and Miri-style interpretation.

## Important APIs and Data Structures

- `ErrorHandled` records evaluation failures that have already produced diagnostics or were too generic to evaluate.
- `ReportedErrorInfo` preserves an `ErrorGuaranteed` and whether the error may appear in otherwise infallible constants.
- `ValTreeCreationError` adapts const-eval failures to the `const_to_valtree` query, including use-site-reportable cases such as oversized or invalid valtrees.
- `InterpErrorInfo` pairs an `InterpErrorKind` with an optional `InterpErrorBacktrace`.
- `UndefinedBehaviorInfo`, `InvalidProgramInfo`, `UnsupportedOpInfo`, and `ResourceExhaustionInfo` are the main error categories.
- `MachineStopType` lets an interpreter machine define custom stop conditions.
- `InterpResult<'tcx, T>` is a guarded newtype around `Result<T, InterpErrorInfo<'tcx>>`; `interp_ok` constructs success values.

## Control Flow

Interpreter code constructs category-specific errors through `err_unsup!`, `err_inval!`, `err_ub!`, `err_exhaust!`, and `err_machine_stop!`. The matching `throw_*` macros use `do yeet` so they compose with `try {}` blocks and `InterpResult`'s `Try` implementation. `InterpErrorKind` converts into `InterpErrorInfo`, capturing or immediately printing a backtrace depending on `tcx.sess.ctfe_backtrace`.

`InterpResult` disarms its internal guard only through explicit handling methods such as `?`, `report_err`, `discard_err`, `unwrap`, `map`, and `and_then`. If an interpreter error is dropped without being handled, `Guard::drop` panics, preventing silent loss of undefined behavior or unsupported-operation errors.

## Dependencies

The file depends on `rustc_abi` for sizes, alignment, and variants; `rustc_errors` for guaranteed diagnostics; `rustc_session::CtfeBacktrace`; `rustc_span` for spans and symbols; and MIR/interpret types such as `AllocId`, `AllocRange`, `ConstAllocation`, `Pointer`, `Scalar`, `ConstAlloc`, and `ConstValue`. It also uses `crate::ty` for types, layouts, thread-local `TyCtxt` access, and valtrees.

## Integration Points

This module is re-exported by `mir::interpret::mod.rs`, making its error enums, result aliases, macros, and `InterpResult` available to the interpreter, const-eval queries, and allocation/value helpers. `queries.rs` converts `ErrorHandled` and `ValTreeCreationError` into user-facing query results. `value.rs` emits `ScalarSizeMismatch`, `InvalidBool`, `InvalidChar`, and `ReadPointerAsInt` through these macros.

## Risks

The guarded `InterpResult` contract is central: adding ways to inspect or drop the inner `Result` can hide UB. Display strings feed diagnostics and test expectations, so wording changes can be observable. `ErrorHandled::Reported` must not be used for warnings or lints because it guarantees compilation failure. Backtrace capture uses TLS and session settings, so accidental eager backtrace work can affect performance.

## Test and Build Signals

Strong signals include successful rustc builds with CTFE enabled, UI tests covering const-eval diagnostics, Miri/interpreter tests that exercise UB and unsupported operations, and query tests for too-generic constants. Debug builds should preserve the size assertion for `InterpErrorInfo` on 64-bit targets and should panic if an `InterpResult` error is accidentally discarded.
