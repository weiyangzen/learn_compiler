# Research: sources/rust/tests/ui/panic-handler/weak-lang-item-2.rs

## Purpose

`sources/rust/tests/ui/panic-handler/weak-lang-item-2.rs` is a Rust UI test for panic handler lang item validation in no_std/no_core contexts. As a run-pass execution test, `weak-lang-item-2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `lang_items`, `test`, `aux-build`, `run-pass`, and `Box`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

External crate declarations include `weak_lang_items as other`.

Semantic focus terms are `lang_items`, `test`, `aux-build`, `run-pass`, and `Box`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Compiletest first builds listed auxiliary crates, then compiles this file against those artifacts. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on declared external crates `weak_lang_items as other`; compiletest auxiliary builds `aux-build:weak-lang-items.rs`.

## Integration Points

It integrates with lang-item collection, panic handler validation, no_std crate checking, and diagnostic tests for invalid handlers. Auxiliary crates named in the directives are part of the integration surface and must be built before the primary fixture. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are panic strategy metadata and lang-item rules are target-sensitive and can fail differently across crates or targets.

## Test/Build Signals

Compiletest directives include `run-pass`; `aux-build:weak-lang-items.rs`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
