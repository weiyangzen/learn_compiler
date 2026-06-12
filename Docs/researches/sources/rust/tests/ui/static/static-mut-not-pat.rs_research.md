# Research: sources/rust/tests/ui/static/static-mut-not-pat.rs

## Purpose
This UI test captures mutable static safety, static item semantics, const evaluation and const contexts for `static-mut-not-pat`. The leading source comment states: Constants (static variables) can be used to match in patterns, but mutable statics cannot. This ensures that there's some form of error if this is attempted. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 const, 1 enum, 2 functions, 2 statics, 2 structs. Key names: `static a`, `function main`, `struct NewBool`, `enum Direction`, `const NEW_FALSE`, `struct Foo`, `static STATIC_MUT_FOO`, `function mutable_statics`. Mutable statics are central data structures, and accesses are expected to require unsafe context or specific raw-reference handling.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `mutable_statics`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `ERROR match bindings cannot shadow statics`, `^ ERROR match bindings cannot shadow statics`.
