# Research: sources/rust/tests/ui/traits/alias/effectively-empty-trait-object-type.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `effectively-empty-trait-object-type` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `trait Empty0`, `trait Empty1`, `trait Empty2`, `type Type0`, `trait Empty3`, `type Type1`, `fn main`.
- unstable features: `trait_alias`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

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
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: at least one trait is required for an object type [E0224]`; `ERROR: at least one trait is required for an object type [E0224]`.
- Source size: 20 line(s); this report was generated from the listed source file only.
