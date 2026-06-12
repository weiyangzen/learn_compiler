# Research: sources/rust/tests/ui/rfcs/rfc-2091-track-caller/std-panic-locations.rs

## Purpose
- This Rust UI test focuses on track_caller propagation, restrictions, and caller-location behavior. It is expected to compile and run successfully, and contains inline expected diagnostics, using a compact crate to pin compiler behavior for `std-panic-locations.rs`.
- Source comments describe intent: ! Test that panic locations for `#[track_caller]` functions in std have the correct / ! location reported. / inspect the `PanicInfo` we receive to ensure the right file is the source.

## Important APIs/Data Structures
- Declared items include 2 fns: `fn main`, `fn assert_panicked`.
- Notable crate/item attributes: `#![allow(unconditional_panic)]`.
- Diagnostic-bearing constructs are marked by inline `//~` annotations such as `^ WARN value assigned to `small` is never read`.

## Control Flow
- Execution or checking is rooted at `main`, which invokes the local test functions and/or constructs the values needed to trigger the compiler behavior.
- Key execution/checking paths cover runtime assertions/macros: `panic!`.
- Inline `//~` annotations identify the exact statements or items expected to produce diagnostics, so control-flow changes can affect stderr normalization.

## Dependencies
- Rust paths pulled into scope: `std::cell::RefCell`, `std::collections::{BTreeMap, HashMap, VecDeque}`, `std::ops::{Index, IndexMut}`, `std::panic::{AssertUnwindSafe, UnwindSafe}`.
- Harness compile flags: `-Zmir-opt-level=4`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `run-pass`; `needs-unwind`; `ignore-backends: gcc`; `revisions: default mir-opt`; `[mir-opt] compile-flags: -Zmir-opt-level=4`.
- Expected diagnostics are embedded inline rather than inferred from external documentation; stderr baselines must stay aligned with these annotations.

## Risks
- Diagnostic wording, span placement, and suggestion applicability are brittle because the test asserts specific compiler errors or notes in source annotations.
- Runtime assertions or drop-order checks can become flaky only if evaluation order, optimization, or panic location behavior changes.
- Caller-location propagation is sensitive to MIR optimization, inlining, shims, trait dispatch, and macro expansion.

## Test/Build Signals
- Compiletest directives: `run-pass`; `needs-unwind`; `ignore-backends: gcc`; `revisions: default mir-opt`; `[mir-opt] compile-flags: -Zmir-opt-level=4`.
- Inline diagnostic annotations: 1 total (0 error-oriented, 1 warning-oriented, 0 note/help-oriented by text scan).
- Runtime/check assertions or macros observed: `panic!`.

## Source-Local Evidence
- Line count: 66; non-empty lines: 53.
- Item count by scan: 2; inline diagnostic count: 1; directive count: 5.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
