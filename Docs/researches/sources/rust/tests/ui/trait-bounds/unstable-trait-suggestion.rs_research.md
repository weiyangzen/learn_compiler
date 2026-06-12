# Research: sources/rust/tests/ui/trait-bounds/unstable-trait-suggestion.rs

## Purpose
This source is a negative diagnostic coverage case for trait-bound diagnostics, centered on `unstable-trait-suggestion` and trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It enables `staged_api`.

## Important APIs/Data Structures
- declared items include `trait Unstable`, `fn foo`, `fn bar`, `fn baz`, `fn main`.
- unstable features: `staged_api`.
- notable attributes: `#[unstable(feature = "step_trait", issue = "42168")]`, `#[stable(feature = "unit_test", since = "1.0.0")]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- feature gates: `staged_api`.

## Integration Points
- This report should be read as a leaf UI test tied to trait predicate parsing, well-formedness, selection, and diagnostic suggestions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=2, HELP=2.
- diagnostic examples: `HELP: consider restricting type parameter `T` with unstable trait `Unstable``; `ERROR: E0277`; `HELP: consider restricting type parameter `T` with unstable trait`; `ERROR: E0277`.
- Source size: 19 line(s); this report was generated from the listed source file only.
