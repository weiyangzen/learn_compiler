# Research: sources/rust/tests/ui/traits/cast-as-dyn-trait-wo-assoc-type-issue-21950.rs

## Purpose
Tests that compiler yields error E0191 when value with existing trait implementation is cast as same `dyn` trait without specifying associated type at the cast.  # Context Original issue: https://github.com/rust-lang/rust/issues/21950 The file is a negative diagnostic coverage case for trait system behavior, centered on `cast-as-dyn-trait-wo-assoc-type-issue-21950` and trait selection, object safety, coercions, and associated-item checking.

## Important APIs/Data Structures
- declared items include `trait Add`, `type Output`, `impl Add`, `type Output`, `trait Meow`, `type Assoc`, `struct Cat`, `impl Meow`, `type Assoc`, `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to trait selection, object safety, coercions, and associated-item checking. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: `Tests that compiler yields error E0191 when value with existing trait implementation`; `is cast as same `dyn` trait without specifying associated type at the cast.`; `# Context`; `Original issue: https://github.com/rust-lang/rust/issues/21950`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: E0191`; `ERROR: E0191`.
- Source size: 34 line(s); this report was generated from the listed source file only.
