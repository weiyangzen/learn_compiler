# Research: sources/rust/tests/run-make/weird-output-filenames/rmake.rs

## Purpose
- Run-make harness script for the `weird-output-filenames` test; it orchestrates compiler/tool invocations and assertions for that scenario.
- Scope note: this report is based only on the listed source file `sources/rust/tests/run-make/weird-output-filenames/rmake.rs`; neighboring files are referenced only as integration points implied by this path or explicit text.
- Size signal: 18 source lines.

## Important APIs/Data Structures
- `fn main`

## Control Flow
- uses `rustc(...)`
- uses `run_fail(...)`
- uses `cwd(...)`
- uses `input(...)`
- `let stderr = rustc().input(f).run_fail().stderr_utf8();`
- `assert!(re.is_match(&stderr));`
- `rustc()`
- The `main` function is the scenario driver and fails the test through command assertions or explicit panics.

## Dependencies
- `use run_make_support::regex::Regex;`
- `use run_make_support::{cwd, rfs, rustc};`

## Integration Points
- Integrated through compiletest run-make directory `sources/rust/tests/run-make/weird-output-filenames`.
- path category `run-make`
- path category `weird-output-filenames`

## Risks
- Primary risk is fixture drift: small source changes can invalidate narrowly targeted rustdoc or run-make expectations.

## Test/Build Signals
- runtime/build assertions in the file determine pass/fail behavior
- pass/fail is driven by the run-make command sequence in `main`
