# Research: sources/rust/tests/ui/traits/const-traits/minicore-drop-fail.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `minicore-drop-fail` and const trait bounds, const impls, const closures, and effect predicates. It enables `no_core, const_trait_impl, const_destruct`.

## Important APIs/Data Structures
- declared items include `struct Contains`, `struct NotDropImpl`, `impl Drop`, `fn drop`, `trait Foo`, `impl Foo`, `struct Conditional`, `impl <anonymous impl>`, `fn drop`, `fn test`, `fn drop_arbitrary`.
- unstable features: `no_core`, `const_trait_impl`, `const_destruct`.
- imports/crates: `extern crate minicore;`, `use minicore::*;`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 4 compiler error site(s).

## Dependencies
- harness directives: `aux-build:minicore.rs`; `compile-flags: --crate-type=lib -Znext-solver`.
- source imports/crates: `extern crate minicore;`; `use minicore::*;`.
- feature gates: `no_core`, `const_trait_impl`, `const_destruct`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `aux-build:minicore.rs`; `compile-flags: --crate-type=lib -Znext-solver`.
- expected diagnostics: ERROR=4.
- diagnostic examples: `ERROR: destructor of `NotDropImpl` cannot be evaluated at compile-time`; `ERROR: destructor of `Contains<NotDropImpl>` cannot be evaluated at compile-time`; `ERROR: destructor of `Conditional<()>` cannot be evaluated at compile-time`; `ERROR: destructor of `T` cannot be evaluated at compile-time`.
- Source size: 37 line(s); this report was generated from the listed source file only.
