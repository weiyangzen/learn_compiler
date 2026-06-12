# Research: sources/rust/tests/ui/dyn-compatibility/default-param-self-projection.rs

## Purpose
This UI test checks dyn compatibility/object-safety rules for traits, associated items, `Self` references, receiver forms, and supertrait predicates. The file-specific focus is `default-param-self-projection.rs` (default param self projection). It carries expected diagnostics such as `ERROR the type parameter `C` must be explicitly specified`.

## Important APIs/Data Structures
- Types/traits/unions: `A`, `D`, `E`.
- Functions/methods: `f`, `main`.
- Impl blocks of interest: `A<()> for ()`, `D for ()`.
- Expected diagnostics: `ERROR the type parameter `C` must be explicitly specified`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates trait object construction, dyn-compatibility checking, receiver dispatch rules, supertrait elaboration, associated item validation, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- dyn-compatibility diagnostics can shift when object-safety rules or trait solver elaboration change.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
