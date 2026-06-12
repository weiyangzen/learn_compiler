# Research: sources/rust/tests/ui/traits/alias/relaxed-bounds.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `relaxed-bounds` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `trait Alias0`, `trait Alias1`, `trait Alias2`, `trait Alias3`, `trait SizedAlias`, `fn take`, `fn main`.
- unstable features: `trait_alias`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 3 compiler error site(s).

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
- expected diagnostics: ERROR=3.
- diagnostic examples: `ERROR: relaxed bounds are not permitted in trait alias bounds`; `ERROR: this relaxed bound is not permitted here`; `ERROR: bound modifier `?` can only be applied to `Sized``.
- Source size: 19 line(s); this report was generated from the listed source file only.
