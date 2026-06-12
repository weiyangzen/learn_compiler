# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/error.rs

## Purpose
This file defines CTFE-specific machine-stop errors and the diagnostic bridge that turns interpreter failures into user-facing const-eval diagnostics. It also builds filtered stack-frame notes for const-eval backtraces.

## Important APIs/Data Structures
- `ConstEvalErrKind` enumerates CTFE machine errors: mutable global access, modified global, recursive static, assertion failure, panic payload/location, immutable-pointer write, and invalid `const_make_global` uses.
- `get_span_and_frames` turns the interpreter stack into a primary span plus compressed `FrameNote` records.
- `report` maps `InterpErrorKind` to `ErrorHandled`, emitting E0080 diagnostics when appropriate.
- `lint` emits lint diagnostics with a CTFE backtrace.

## Control Flow
Machine errors convert into `InterpErrorInfo` through `MachineStop`. Reporting first filters already-reported and too-generic/layout-reference cases into non-emitting `ErrorHandled` variants. Other errors gather the current stack, create an E0080 diagnostic, add pointer-byte help or raw-byte notes for specific UB/unsupported pointer cases, call a supplied closure to add context/backtrace labels, emit, and classify the result as const-eval or allowed-in-infallible.

## Dependencies
The file depends on interpreter errors, `Frame::generate_stacktrace_from_stack`, `ReportedErrorInfo`, `UndefinedBehaviorInfo`, `UnsupportedOpInfo`, `LayoutError`, rustc diagnostic APIs, and local diagnostic structs from `errors.rs`.

## Integration Points
`eval_queries.rs` calls `report` through `report_eval_error` and `report_validation_error`. `machine.rs` raises `ConstEvalErrKind` values from machine hooks. `errors.rs` provides the `FrameNote` and raw-byte subdiagnostics consumed here.

## Risks
Diagnostic quality depends on stack filtering and span availability; dummy or macro-expanded spans can suppress labels. Some invalid programs are allowed in infallible promoteds, so changing allowed categories can alter query behavior. The raw-byte note path relies on allocation IDs still being printable after error handling.

## Test/Build Signals
Useful signals include UI tests for E0080, const panics, assertion failures, recursive statics, mutable static access, pointer-as-int diagnostics, raw-byte notes for validation errors, and backtrace compression. Build failures indicate drift in interpreter error variants or diagnostic derive structures.
