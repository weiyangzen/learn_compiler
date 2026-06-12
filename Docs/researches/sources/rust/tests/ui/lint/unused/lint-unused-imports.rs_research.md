# Research: sources/rust/tests/ui/lint/unused/lint-unused-imports.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `lint unused imports`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`, `bar`, `a`, `b`, `cc`, `f`, `g`, `h`, `main`; structs `C`, `Point`, `Square`; traits `A`, `B`, `B2`; modules `test2`, `test`, `foo`, `bar`, `c`; 2 impl block(s); lint attributes `deny(unused_imports)`, `allow(dead_code)`, `allow(unused_imports)`, `allow(unused_variables)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. Notable flow constructs include `for` loops, `if`/`else` branches.

## Dependencies
imports `bar::c::cc as cal`, `std::mem::*`, `std::fmt::{}`, `std::option::Option::{Some, None}`, `test::A`, `test::B`, `test::B2`, `test2::{foo, bar}`.

## Integration Points
Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
inline diagnostics: ERROR=8.

## Source-Derived Notes
- Notable comments: everything imported | Should get errors for both 'Some' and 'None' | Be sure that if we just bring some methods into scope that they're also.
- Lint/topic tokens seen in source: `unused`, `unused_imports`, `unused_variables`, `dead_code`, `ed`.
