# Research: sources/rust/tests/ui/lint/dead-code/lint-dead-code-3.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(unused_variables)], #![allow(non_camel_case_types)], #![allow(clashing_extern_declarations)], #![deny(dead_code)], #![crate_type="lib"]
- Lint knobs referenced: lint clashing_extern_declarations, lint dead_code
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct Foo, struct Foo2, enum c_void, enum c_void, trait Trait, impl Foo, impl Foo2, impl Trait for isize, const c_void, const c_void.

## Control Flow
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ERROR: struct `Foo` is never constructed, expected ERROR: method `foo` is never used, expected ERROR: function `bar` is never used, expected ERROR: enum `c_void` is never used, expected ERROR: function `free` is never used, expected ERROR: function `blah` is never used, expected ERROR: function `blah` is never used.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
