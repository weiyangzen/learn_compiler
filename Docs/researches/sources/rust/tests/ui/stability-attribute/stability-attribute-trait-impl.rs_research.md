# Research: sources/rust/tests/ui/stability-attribute/stability-attribute-trait-impl.rs

## Purpose
This UI test captures stability attribute checking, unstable feature gating, stable API exposure for `stability-attribute-trait-impl`. The leading source comment states: Note: If rust_cold_cc is stabilized, switch this to another (unstable) ABI. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 8 impls, 2 structs, 2 traits. Key names: `struct StableType`, `struct UnstableType`, `trait StableTrait`, `trait UnstableTrait`, `impl UnstableTrait for UnstableType`, `impl StableTrait for UnstableType`, `impl UnstableTrait for StableType`, `impl StableTrait for !`, `impl StableTrait for extern "rust-cold" fn()`, `impl StableTrait for StableType`, `impl StableTrait for fn() -> !`, `impl StableTrait for fn() -> UnstableType`, `function main`. Important attributes/features: `feature(staged_api, never_type, rust_cold_cc)`, `stable(feature = "a", since = "3.3.3")`, `unstable(feature = "b", issue = "none")`, `stable(feature = "c", since = "3.3.3")`, `unstable(feature = "d", issue = "none")`, `unstable(feature = "e", issue = "none")`, `unstable(feature = "f", issue = "none")`, `unstable(feature = "g", issue = "none")`, `unstable(feature = "h", issue = "none")`, `unstable(feature = "i", issue = "none")`, `unstable(feature = "j", issue = "none")`, `unstable`; 3 additional entries omitted from this summary.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(staged_api, never_type, rust_cold_cc)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with staged API stability checking, feature implication logic, and unstable-use diagnostics. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Feature-name, stabilization-version, or staged-api policy changes can alter diagnostics without changing the surface syntax. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `^ ERROR module has missing stability attribute`, `^ ERROR an \`#[unstable]\` annotation here has no effect [ineffective_unstable_trait_impl]`, `^ ERROR an \`#[unstable]\` annotation here has no effect [ineffective_unstable_trait_impl]`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
