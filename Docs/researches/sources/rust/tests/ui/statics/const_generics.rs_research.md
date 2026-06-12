# Research: sources/rust/tests/ui/statics/const_generics.rs

## Purpose
This UI test captures static item semantics, const evaluation and const contexts, feature gate handling for `const_generics`. The leading source comment states: ! Check that we lose the information that `BAR` points to `FOO` ! when going through a const generic. ! This is not an intentional guarantee, it just describes the status quo. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 consts, 2 functions, 2 statics. Key names: `static FOO`, `const BAR`, `function foo`, `const X`, `static usize`, `function main`. Important attributes/features: `feature(adt_const_params, unsized_const_params)`, `allow(incomplete_features)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(adt_const_params, unsized_const_params)`, `allow(incomplete_features)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful compilation and execution under compiletest.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
