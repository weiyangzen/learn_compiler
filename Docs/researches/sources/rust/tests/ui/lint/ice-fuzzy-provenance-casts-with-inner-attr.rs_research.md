# Research: sources/rust/tests/ui/lint/ice-fuzzy-provenance-casts-with-inner-attr.rs

## Purpose
Exercises rustc lint behavior for `ice_fuzzy_provenance_casts_with_inner_attr` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(strict_provenance_lints)], #![core::contracts::ensures(|ret| ret.is_none_or(Stars::is_valid))]
- Declared Rust items include const u32, const Ts, const u32, fn foo.

## Control Flow
- Compiletest first applies directives such as edition:2024, compile-flags: -Wfuzzy-provenance-casts, expected diagnostic: ^ ERROR too many leading `super` keywords [E0433], expected diagnostic: | ERROR cannot find type `Ts` in this scope [E0425], expected diagnostic: | ERROR `#[prelude_import]` is for use by rustc only [E0658], expected diagnostic: | WARN strict provenance disallows casting integer `usize` to pointer `*const u32`, expected diagnostic: ^ ERROR use of unstable library feature `contracts` [E0658], expected diagnostic: | ERROR inner macro attributes are unstable [E0658].
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Wfuzzy-provenance-casts
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses core library APIs in the test surface.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: compile-flags: -Wfuzzy-provenance-casts.
- Expected diagnostics include expected ^ ERROR too many leading `super` keywords [E0433], expected | ERROR cannot find type `Ts` in this scope [E0425], expected | ERROR `#[prelude_import]` is for use by rustc only [E0658], expected | WARN strict provenance disallows casting integer `usize` to pointer `*const u32`, expected ^ ERROR use of unstable library feature `contracts` [E0658], expected | ERROR inner macro attributes are unstable [E0658], expected | ERROR cannot find type `Stars` in this scope [E0433], expected ^ ERROR `main` function not found in crate.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
