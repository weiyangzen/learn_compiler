# Research: sources/rust/tests/ui/static/thread-local-in-ctfe.rs

## Purpose
This UI test captures static item semantics, thread-local static handling, const evaluation and const contexts for `thread-local-in-ctfe`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 3 consts, 2 functions, 3 statics. Key names: `static A`, `static B`, `static C`, `const D`, `const E`, `const fn`, `function f`, `function main`. Important attributes/features: `feature(thread_local)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `f`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(thread_local)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 5 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 5 inline expected-diagnostic marker(s), including `^ ERROR thread-local statics cannot be accessed at compile-time`, `^ ERROR thread-local statics cannot be accessed at compile-time`, `^ ERROR thread-local statics cannot be accessed at compile-time`, `^ ERROR thread-local statics cannot be accessed at compile-time`, `^ ERROR thread-local statics cannot be accessed at compile-time`. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
