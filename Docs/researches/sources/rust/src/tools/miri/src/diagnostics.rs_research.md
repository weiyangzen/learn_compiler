# Research: sources/rust/src/tools/miri/src/diagnostics.rs

## Purpose
This file centralizes Miri-specific diagnostics. It turns interpreter termination reasons, UB reports, non-halting warnings/notes, leak reports, and internal Miri ICE context into rustc diagnostics with stack traces, labels, notes, and help text.

## Important APIs and Data Structures
- `TerminationInfo` enumerates machine-stop reasons such as exit, abort, isolation rejection, borrow-model UB, data races, GenMC skip, deadlocks, symbol conflicts, and unsupported foreign items.
- `RacingOp` stores action, thread, and span information for data-race reports.
- `NonHaltingDiagnostic` enumerates warnings and notes that do not stop execution.
- `DiagLevel` maps local diagnostic levels to rustc levels.
- `prune_stacktrace` applies Miri backtrace style and removes runtime frames when appropriate.
- `report_result` handles fatal interpreter results and returns normal exit code plus leak-check flag when execution completed.
- `report_leaks` emits allocation leak diagnostics.
- `report_msg` is the common rustc diagnostic emission helper.
- `SpanDedupDiagnostic` plus `dedup_diagnostic` suppress repeated non-halting diagnostics by span.

## Control Flow
Fatal result reporting first checks for `MachineStop` payloads and handles special cases such as normal exit, GenMC skip, and global deadlock. It selects a title and help text based on the error kind, prunes the stacktrace, optionally dumps allocation content for uninitialized-byte UB, and emits the final diagnostic. Global deadlock reports every blocked thread's stack separately. Non-machine-stop interpreter errors are classified into UB, resource exhaustion, unsupported operation, or invalid program, with impossible cases escalated as bugs after printing an interpreter backtrace.

Non-halting diagnostics generate a stacktrace, choose label severity and title by variant, attach variant-specific notes/help, and emit through `report_msg`. Deduplication compares both the current user-relevant span and the actual operation span after skipping `track_caller` frames.

## Dependencies
The file depends on rustc diagnostic types, spans, Miri stacktrace generation, borrow-tracker diagnostic data, concurrency thread information, allocation leak data, interpreter error categories, and Miri machine configuration such as backtrace style and data-race mode.

## Integration Points
`eval.rs` calls `report_result` after `run_threads` and `report_leaks` during leak checking. Miri machine and eval-context extension traits expose `emit_diagnostic`, `handle_ice`, and `dedup_diagnostic` to shims, memory code, weak-memory emulation, GenMC warnings, isolation handling, and borrow trackers. Thread management supplies blocked stacks and display names for deadlock and multi-thread diagnostics.

## Risks
Diagnostic classification must stay aligned with new `InterpErrorKind`, `TerminationInfo`, and `NonHaltingDiagnostic` variants; missing arms can either under-explain errors or hit bug paths. Stack pruning must retain at least one useful frame, especially for runtime-originated issues. `report_msg` asserts that a usable span exists, relying on main-signature checks and origin spans. Deadlock reporting treats the active thread specially because it may be terminated.

## Test and Build Signals
Signals include UI tests for Miri UB messages, data-race diagnostics, borrow-tracker history, isolation warnings, GenMC warnings, weak-memory outdated-load notes, global and local deadlocks, leak reports, and backtrace styles. Compile checks catch enum exhaustiveness when new diagnostics are added.
