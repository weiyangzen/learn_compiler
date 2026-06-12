# Research: sources/rust/tests/ui/lint/clashing-extern-fn.rs

## Purpose
Exercises rustc lint behavior for `clashing_extern_fn` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"], #![feature(pattern_type_macro, pattern_types)]
- Lint knobs referenced: lint improper_ctypes
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct Banana, struct Banana, struct that, struct Banana, struct Banana, struct Banana, struct Banana, struct that, struct Banana, struct Banana.
- Export control is exercised through `#[no_mangle]` or no-mangle related compile flags.

## Control Flow
- Compiletest first applies directives such as check-pass, aux-build:external_extern_fn.rs, expected diagnostic: ^ WARN `extern_link_name` redeclared with a different signature, expected diagnostic: ^ WARN `some_other_extern_link_name` redeclares `some_other_new_name` with a different, expected diagnostic: ^ WARN `other_both_names_different` redeclares `link_name_same` with a different, expected diagnostic: ^ WARN `weigh_banana` redeclared with a different signature, expected diagnostic: ^ WARN `weigh_banana` redeclared with a different signature, expected diagnostic: ^ WARN `weigh_banana3` redeclared with a different signature.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- extern crate external_extern_fn
- use super::T
- use std::cell::UnsafeCell
- use std::num::NonZero
- use std::pat::pattern_type
- aux-build external_extern_fn.rs
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.
- Uses core library APIs in the test surface.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Uses compiletest auxiliary-build support, so changes to companion crate names or exported symbols can affect this test.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass, aux-build:external_extern_fn.rs.
- Expected diagnostics include expected WARN `clash` redeclared with a different signature, expected ^ WARN `extern_link_name` redeclared with a different signature, expected ^ WARN `some_other_extern_link_name` redeclares `some_other_new_name` with a different, expected ^ WARN `other_both_names_different` redeclares `link_name_same` with a different, expected WARN `different_mod` redeclared with a different signature, expected WARN `variadic_decl` redeclared with a different signature, expected ^ WARN `weigh_banana` redeclared with a different signature, expected ^ WARN `weigh_banana` redeclared with a different signature.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
