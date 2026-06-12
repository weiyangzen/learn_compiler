# Research: sources/rust/tests/ui/specialization/broken-mir-drop-glue-107228.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, drop order and destructors for `broken-mir-drop-glue-107228`. The leading source comment states: issue: rust-lang/rust#107228 ICE broken MIR in DropGlue The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 functions, 1 impl, 1 struct, 1 trait, 2 type aliass. Key names: `trait SpecTrait`, `type alias Assoc`, `impl SpecTrait for C`, `type alias Assoc`, `struct AssocWrap`, `function instantiate`, `function main`. Important attributes/features: `feature(specialization)`, `allow(incomplete_features)`. The source uses specialization syntax such as `default impl` or default trait items, so the important semantic unit is the relationship between a blanket implementation and a more specific implementation.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `instantiate`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization)`, `crate_type="lib"`, `allow(incomplete_features)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
