# Research: sources/rust/tests/ui/print_type_sizes/packed.rs

## Purpose
This type layout printing UI test exercises compiler output stability, visibility enforcement. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/print_type_sizes/packed.rs`.

## Important APIs/Data Structures
- Local declarations: `struct Packed1`, `struct Packed2`, `struct Packed2C`, `struct Padded`.
- Crate attributes/features: `#![allow(dead_code)]`.
- Compiler flags/requests under test include `-Z print-type-sizes`, `-Zprint-type-sizes`.

## Control Flow
- The file is primarily declarative; compiletest drives rustc over the crate and checks item visibility, layout output, or diagnostics without a complex runtime path.
- The body contains straight-line declarations plus compiletest annotations, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ compile-flags: -Z print-type-sizes --crate-type=lib; //@ build-pass; //@ no-pass-override (codegen affects -Zprint-type-sizes).

## Integration Points
- Connects to `-Z print-type-sizes` layout reporting, where output files assert stable type names, discriminants, niches, padding, and field ordering.

## Risks
- Because this is a type layout printing UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Output-format changes can be intentional but will require synchronized expected-output updates; otherwise the UI test becomes noisy.

## Test/Build Signals
- Found 3 compiletest directive(s), including `//@ compile-flags: -Z print-type-sizes --crate-type=lib`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- Command-line flags in the source are part of the test contract and must be preserved when moving or refactoring it.
- Targeted validation command: `./x.py test sources/rust/tests/ui/print_type_sizes/packed.rs` (or the corresponding UI-test shard in the Rust test harness).
