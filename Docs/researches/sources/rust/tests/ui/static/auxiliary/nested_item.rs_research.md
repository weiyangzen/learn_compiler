# Research: sources/rust/tests/ui/static/auxiliary/nested_item.rs

## Purpose
This UI test captures static item semantics for `nested_item`. The leading source comment states: original problem The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 4 statics, 3 structs. Key names: `function foo`, `static foo`, `struct Foo`, `impl Foo`, `function foo`, `static X`, `struct Parser`, `function in_doctype`, `static DOCTYPEPattern`, `struct Bar`, `impl Foo`, `function bar`, `static X`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foo`, `foo`, `in_doctype`, `bar`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
