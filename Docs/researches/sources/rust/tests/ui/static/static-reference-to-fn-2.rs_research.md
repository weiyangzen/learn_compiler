# Research: sources/rust/tests/ui/static/static-reference-to-fn-2.rs

## Purpose
This UI test captures static item semantics, borrow checking, drop order and destructors for `static-reference-to-fn-2`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 8 functions, 1 impl, 7 statics, 1 struct, 2 type aliass. Key names: `function id`, `struct StateMachineIter`, `type alias StateMachineFunc`, `static str`, `impl Iterator for StateMachineIter<'a>`, `type alias Item`, `static str`, `function next`, `static str`, `function state1`, `static str`, `function state2`, `static str`, `function state3`, and 5 more. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `id`, `next`, `state1`, `state2`, `state3`, `finished`, `state_iter`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `^ ERROR temporary value dropped while borrowed`, `^ ERROR temporary value dropped while borrowed`, `^ ERROR temporary value dropped while borrowed`, `^ ERROR cannot return value referencing temporary value`.
