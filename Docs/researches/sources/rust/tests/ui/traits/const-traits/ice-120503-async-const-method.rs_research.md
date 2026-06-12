# Research: sources/rust/tests/ui/traits/const-traits/ice-120503-async-const-method.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `ice-120503-async-const-method` and const trait bounds, const impls, const closures, and effect predicates.

## Important APIs/Data Structures
- declared items include `trait MyTrait`, `impl MyTrait`, `fn bar`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 5 compiler error site(s).

## Dependencies
- harness directives: `edition: 2021`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `edition: 2021`.
- expected diagnostics: ERROR=5.
- diagnostic examples: `ERROR: expected one of `extern``; `ERROR: functions in trait impls cannot be declared const`; `ERROR: functions cannot be both `const` and `async``; `ERROR: method `bar` is not a member`; `ERROR: cannot find function`.
- Source size: 16 line(s); this report was generated from the listed source file only.
