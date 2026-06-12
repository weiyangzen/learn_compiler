# Research: sources/rust/src/bootstrap/src/core/build_steps/test/compiletest.rs

## Purpose

This file defines the bootstrap-side representation of compiletest modes. It is a small adapter between bootstrap test suite orchestration and the `src/tools/compiletest` command-line interface.

The key point is that compiletest modes are not the same thing as suite directories. A single mode can be used by multiple suites, and one suite can be run in multiple modes.

## Important APIs and Data Structures

- `CompiletestMode` is a `pub(crate)` enum with variants for all modes bootstrap knows how to pass to compiletest: `Assembly`, `Codegen`, `CodegenUnits`, `CoverageMap`, `CoverageRun`, `Crashes`, `Debuginfo`, `Incremental`, `MirOpt`, `Pretty`, `RunMake`, `RustdocHtml`, `RustdocJs`, `RustdocJson`, and `Ui`.
- `CompiletestMode::as_str` returns the exact mode string passed to compiletest, such as `ui`, `run-make`, `coverage-run`, or `rustdoc-json`.
- `Display` delegates to `as_str`.
- `Debug` delegates to `Display`, so debug output uses the compiletest CLI spelling rather than Rust enum variant names.

## Control Flow

There is no runtime orchestration in this file. The flow is:

1. Bootstrap code in `test.rs` selects a `CompiletestMode`.
2. `Compiletest::run` calls `mode.as_str()` when constructing `--mode`.
3. Formatting paths call `Display` or `Debug`, which also resolve through `as_str`.

The enum comments document that mode names must stay synchronized with compiletest's own `TestMode`. That synchronization is manual.

## Dependencies

- Only depends on `std::fmt`.
- Used by `sources/rust/src/bootstrap/src/core/build_steps/test.rs`, which imports it as `crate::core::build_steps::test::compiletest::CompiletestMode`.
- Indirectly depends on compiletest accepting the strings produced by `as_str`.

## Integration Points

- `test.rs` uses the enum in the `test!` macro declarations for normal suites.
- Hand-written flows for coverage and MIR optimization use `Coverage::ALL_MODES`, `CoverageRunRustdoc`, and `MirOpt` with these variants.
- `Compiletest::run` passes `mode.as_str()` as the `--mode` CLI argument and includes `mode` in grouped test messages and build metrics.
- Mode equality checks in `test.rs` drive special behavior for codegen, run-make, rustdoc JS/JSON/HTML, debuginfo, coverage, and mir-opt.

## Risks

- Any mismatch between `as_str` and compiletest's `TestMode` names will fail at runtime rather than at compile time.
- Adding a new test suite may require either a new mode here or reuse of an existing mode; the suite-to-mode relationship is not one-to-one.
- Because `Debug` prints CLI strings, developers expecting enum variant names in logs may miss that output is intentionally user-facing.
- Alphabetical tidy comments imply ordering conventions; adding variants outside the marked range can trigger tidy or review churn.

## Test and Build Signals

- A successful compile of bootstrap checks that all referenced enum variants exist.
- Runtime validation comes from `./x.py test` suites that invoke `Compiletest::run` and pass `--mode <as_str>`.
- Specific signals include successful execution of suites such as `tests/ui` with `ui`, `tests/run-make` with `run-make`, `tests/coverage` with `coverage-map` and `coverage-run`, and rustdoc suites with their rustdoc-specific mode strings.
