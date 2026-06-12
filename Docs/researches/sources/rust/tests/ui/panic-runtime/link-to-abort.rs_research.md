# Research: sources/rust/tests/ui/panic-runtime/link-to-abort.rs

## Purpose

`sources/rust/tests/ui/panic-runtime/link-to-abort.rs` is a Rust UI test for panic runtime crate selection, linking, and strategy compatibility. As a run-pass execution test, `link-to-abort.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `abort`, `compile-flags`, `run-pass`, and `feature(`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `feature(panic_abort)`.

External crate declarations include `panic_abort`.

Semantic focus terms are `abort`, `compile-flags`, `run-pass`, and `feature(`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on declared external crates `panic_abort`; harness configuration `compile-flags:-C panic=abort`, and `ignore-backends: gcc`; the panic runtime and libstd panic APIs.

## Integration Points

It integrates with panic strategy selection, panic runtime crates, crate metadata, and linker compatibility checks. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets; target filters in compiletest directives must stay aligned with platform support; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

Compiletest directives include `run-pass`; `compile-flags:-C panic=abort`; `no-prefer-dynamic`; `ignore-backends: gcc`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
