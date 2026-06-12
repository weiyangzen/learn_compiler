# Research: sources/rust/tests/ui/traits/alias/syntax-fail.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `syntax-fail` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `trait Foo`, `trait B`, `trait C`, `trait D`, `fn main`.
- unstable features: `trait_alias`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 4 compiler error site(s).

## Dependencies
- feature gates: `trait_alias`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=4.
- diagnostic examples: `ERROR: trait aliases cannot be `auto``; `ERROR: trait aliases cannot be `unsafe``; `ERROR: bounds are not allowed on trait aliases`; `ERROR: bounds are not allowed on trait aliases`.
- Source size: 10 line(s); this report was generated from the listed source file only.
