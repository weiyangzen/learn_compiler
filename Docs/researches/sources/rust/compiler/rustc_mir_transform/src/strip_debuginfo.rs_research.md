# Research: sources/rust/compiler/rustc_mir_transform/src/strip_debuginfo.rs

## Purpose
This file defines a required MIR pass that conditionally strips local variable debug information. It keeps parameter debug info while removing non-parameter local debug info under configured modes, then cleans statement-level debug references that would point at removed locals.

## Important APIs and Data Structures
`StripDebugInfo` implements `MirPass`. It is controlled by `rustc_session::config::MirStripDebugInfo` with modes `None`, `AllLocals`, and `LocalsInTinyFunctions`.

`drop_invalid_debuginfos` is a helper that recomputes debug-info locals with `debuginfo_locals(body)` and calls `retain_locals` on statement debuginfo lists and `after_last_stmt_debuginfos`.

## Control Flow
`is_enabled` checks the unstable `mir_strip_debuginfo` option. `run_pass` returns immediately for `None`; strips all local debug info for `AllLocals`; and for `LocalsInTinyFunctions`, only strips when the start block directly returns. Retention keeps only `VarDebugInfoContents::Place` entries whose local is a function argument and not the return place. After `var_debug_info` is filtered, invalid statement debug info is removed.

## Dependencies
The pass depends on MIR body/debug-info data structures, `START_BLOCK`, `RETURN_PLACE`, and `TerminatorKind::Return`. It relies on the dataflow debuginfo helper to compute the remaining legal local set.

## Integration Points
It runs in the MIR transform pipeline as a required pass when enabled. The validator's debug-info checks depend on statement debug info not naming locals that no longer exist in `var_debug_info`, which is why `drop_invalid_debuginfos` is part of the pass.

## Risks
The pass intentionally trades debuggability for reduced work later. If the retention predicate is changed incorrectly, argument debug info or return-place handling could regress. Failing to clean statement debuginfos after removing variable records would produce invalid MIR debug metadata.

## Test and Build Signals
Relevant signals are MIR debuginfo tests under each strip mode, especially tiny functions and parameter-only retention. Validator failures mentioning locals not in debuginfo would indicate a cleanup regression.
