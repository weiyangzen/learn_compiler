# Research: sources/rust/tests/ui/lint/inline-trait-and-foreign-items.rs

## Purpose
Exercises rustc lint behavior for `inline_trait_and_foreign_items` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(extern_types)], #![feature(impl_trait_in_assoc_type)], #![warn(unused_attributes)]
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include trait Trait, impl Trait for (), impl Trait; //~ ERROR unconstrained opaque type, type T, type U, type T, type U, type T, const X, const X.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: | WARN previously accepted, expected diagnostic: | WARN previously accepted.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected WARN attribute cannot be used on, expected | WARN previously accepted, expected ERROR attribute cannot be used on, expected WARN attribute cannot be used on, expected | WARN previously accepted, expected ERROR attribute cannot be used on, expected ERROR attribute cannot be used on, expected ERROR unconstrained opaque type.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
