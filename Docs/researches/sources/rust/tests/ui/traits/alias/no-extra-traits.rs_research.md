# Research: sources/rust/tests/ui/traits/alias/no-extra-traits.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `no-extra-traits` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `trait ObjA`, `trait ObjB`, `trait _0`, `trait _1`, `type _T00`, `type _T01`, `type _T02`, `type _T03`, `trait _2`, `trait _3`, `trait _4`, `type _T10`, ....
- unstable features: `trait_alias`.
- imports/crates: `use std::marker::Unpin;`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point expected-error annotations pin 28 compiler error site(s).

## Dependencies
- source imports/crates: `use std::marker::Unpin;`.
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
- expected diagnostics: ERROR=28.
- diagnostic examples: `ERROR: only auto traits can be used as additional traits in a trait object [E0225]`; `ERROR: only auto traits can be used as additional traits in a trait object [E0225]`; `ERROR: only auto traits can be used as additional traits in a trait object [E0225]`; `ERROR: only auto traits can be used as additional traits in a trait object [E0225]`; `ERROR: only auto traits can be used as additional traits in a trait object [E0225]`.
- Source size: 121 line(s); this report was generated from the listed source file only.
