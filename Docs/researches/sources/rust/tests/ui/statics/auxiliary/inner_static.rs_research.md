# Research: sources/rust/tests/ui/statics/auxiliary/inner_static.rs

## Purpose
This UI test captures static item semantics, const evaluation and const contexts, trait solving for `inner_static`. The leading source comment states: ! Test for inner statics with the same name. ! ! Before, the path name for all items defined in methods of traits and impls never The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 7 functions, 3 impls, 1 mod, 6 statics, 3 structs. Key names: `struct A`, `struct B`, `mod test`, `struct A`, `impl A<T>`, `function foo`, `static a`, `function bar`, `static a`, `impl A<T>`, `function foo`, `static a`, `function bar`, `static a`, and 6 more. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foo`, `bar`, `foo`, `bar`, `foo`, `bar`, `foo`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
