# Research: sources/rust/tests/ui/unpretty/staged-api-invalid-path-108697.rs

## Purpose

`sources/rust/tests/ui/unpretty/staged-api-invalid-path-108697.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides negative diagnostic coverage for a named regression for the source pattern named by `staged-api-invalid-path-108697.rs`. The file-level comments state the scenario as: issue: rust-lang/rust#108697 ICE: tcx.resolutions(()) is not supported for local crate -Zunpretty=mir on invalid module path with staged_api

## Important APIs/Data Structures

Important declared items are `mod foo`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `mod foo`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Configuration directives: `compile-flags: -Zunpretty=mir`. Nightly feature gates appear in crate attributes: `staged_api`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/staged-api-invalid-path-108697.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=mir`, `normalize-stderr: "lol`: .*\(" -> "lol`: $$FILE_NOT_FOUND_MSG ("`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=mir`, `normalize-stderr: "lol`: .*\(" -> "lol`: $$FILE_NOT_FOUND_MSG ("`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/staged-api-invalid-path-108697.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
