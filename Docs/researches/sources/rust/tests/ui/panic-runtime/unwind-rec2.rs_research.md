# Research: sources/rust/tests/ui/panic-runtime/unwind-rec2.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/unwind-rec2.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a run-fail execution test, `unwind-rec2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `run-fail`, and `Vec`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `build1`, `build2`, and `main`; structs: `Blk`.

Semantic focus terms are `run-fail`, and `Vec`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-fail execution test.

## Dependencies

This test depends on harness configuration `needs-subprocess`.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `run-fail`; `error-pattern:explicit panic`; `needs-subprocess`. Useful signals: compiletest should classify this as a run-fail execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; error-pattern matching is part of the expected stderr contract; runtime exit status and stderr/stdout behavior are validation signals.
