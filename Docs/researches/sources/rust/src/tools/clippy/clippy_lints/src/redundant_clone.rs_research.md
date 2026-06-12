# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_clone.rs

## Purpose
Implements `REDUNDANT_CLONE`, finding clone-like calls on owned values that are dropped or not meaningfully used afterward. It covers `Clone::clone`, `to_owned`, `to_string` for `String`, and path/os-string conversion patterns.

## Important APIs/Data Structures
`MirLocalUsage` and `CloneUsage` summarize MIR local use after a clone. Helpers include `is_call_with_ref_arg`, `find_stmt_assigns_to`, `base_local_and_movability`, and `visit_clone_usage`. `PossibleBorrowerMap` verifies borrow exclusivity.

## Control Flow
`check_fn` obtains optimized MIR, skips functions with unsatisfiable predicates, walks basic blocks, identifies clone-like calls taking a `&T`, finds the source local, checks move safety and borrower state, then inspects future local usage before emitting a removal suggestion.

## Dependencies
Uses Clippy MIR utilities, rustc optimized MIR, type diagnostics, local usage analysis, span source text, and rustc HIR lint roots.

## Integration Points
Runs at function level rather than expression level. It integrates with MIR borrow/local lifetime analysis and rustc lang items for `Clone`, `String`, `PathBuf`, `OsString`, and `Deref`.

## Risks
The analysis is conservative but still depends on optimized MIR shape. Loops, projections through `Drop` types, manual drop, copies from slices, and live clones can invalidate simple source-level reasoning.

## Test/Build Signals
Tests should include redundant and necessary clones, loops, borrowed aliases, mutation/consumption after clone, `to_owned`/`to_string`/`to_path_buf`, drop types, `ManuallyDrop`, macro spans, and MIR API changes.
