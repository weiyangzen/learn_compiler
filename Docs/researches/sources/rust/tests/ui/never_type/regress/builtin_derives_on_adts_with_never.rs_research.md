# Research: sources/rust/tests/ui/never_type/regress/builtin_derives_on_adts_with_never.rs

## Purpose
This UI test exercises never type checking, fallback, and diagnostics through `builtin_derives_on_adts_with_never`. The leading in-file note says: Regression test for <https://github.com/rust-lang/rust/issues/154900>.. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `struct S`, `struct S2`, `enum E`.
- Attributes visible in the source include `#![feature(never_type)]`, `#![crate_type = "lib"]`, `#![warn(unreachable_code)]`, `#[derive(Clone, PartialEq, Eq, PartialOrd, Ord, Hash, Debug)]`.
- Size signal: 21 total line(s), 17 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- No conventional `main` entry point is present; the file is intended as a library-style, auxiliary, parser, or missing-entry diagnostic case.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(never_type)]`.

## Integration Points
The test integrates with never type fallback, coercions, pattern exhaustiveness, and edition/lint behavior. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
