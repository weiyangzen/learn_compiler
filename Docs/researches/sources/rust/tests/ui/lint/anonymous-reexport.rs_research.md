# Research: sources/rust/tests/ui/lint/anonymous-reexport.rs

## Purpose
Exercises rustc lint behavior for `anonymous_reexport` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(unused_imports)], #![crate_type = "rlib"]
- Lint knobs referenced: lint unused_imports
- Declared Rust items include struct Bar, trait Foo, type TyFoo, type TyBar, mod my_mod.

## Control Flow
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use self::my_mod::TyBar as _
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Expected diagnostics include expected ERROR unused import, expected ERROR unused import, expected ERROR unused import, expected ERROR unused import, expected ERROR unused import, expected ERROR unused imports.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
