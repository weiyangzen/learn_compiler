# Research: sources/rust-clippy/clippy_lints/src/redundant_clone.rs

## Purpose
This file implements `REDUNDANT_CLONE`, a MIR-based nursery lint that detects cloning an owned non-`Copy` value when the original can be moved or when the clone is not needed before the original is dropped.

## Important APIs/Data Structures
Important helpers are `is_call_with_ref_arg`, `find_stmt_assigns_to`, `base_local_and_movability`, and `visit_clone_usage`. `CloneUsage` records later use/consume/mutate locations. `MirLocalUsage` distinguishes unused, used-at-location, and unknown. `PossibleBorrowerMap` is used to prove only expected borrows are alive.

## Control Flow
`check_fn` skips functions with unsatisfiable predicates, then walks optimized MIR terminators. It recognizes calls to `Clone::clone`, `to_owned`, `to_string` for `String`, and deref-based conversions such as `Path::to_path_buf` and `OsStr::to_os_string`. It traces the borrowed local, verifies movability and borrow state, scans later usage of original and clone, and emits a removal suggestion on the method-call suffix.

## Dependencies
The lint depends on optimized MIR, Clippy MIR local-use utilities, type helpers for `Copy`, `Drop`, ref peeling, diagnostic symbols, lang items, and source-text span extraction.

## Integration Points
It runs as a late lint over functions and relies on rustc MIR generation. It reports through the source scope lint root rather than only the current HIR node.

## Risks
MIR analysis is conservative around loops, projections, borrowed fields, `ManuallyDrop`, clone lifetimes, and uncertain usage. False negatives are expected; false positives are mitigated by borrow-aliveness checks and movability checks.

## Test/Build Signals
Tests should cover redundant and necessary clones, later original use, clone mutation, loops, field/slice projections, `to_owned`, `to_string`, `PathBuf`/`OsString`, `ManuallyDrop`, and functions with impossible predicates. Build issues are likely from MIR terminator or local-usage API changes.
