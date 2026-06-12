# Research: sources/rust/tests/ui/lint/let_underscore/issue-119697-extra-let.rs

## Purpose
Exercises rustc lint behavior for `issue_119697_extra_let` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(let_underscore_drop)], #![feature(type_alias_impl_trait)]
- Lint knobs referenced: lint let_underscore_drop
- Declared Rust items include struct Foo, impl Sized;, type must, type Tait, type that, type that, fn ice_cold, fn main.

## Control Flow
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

## Test/Build Signals
- Expected diagnostics include expected ERROR non-binding let on a type that has a destructor, expected ERROR non-binding let on a type that has a destructor.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
