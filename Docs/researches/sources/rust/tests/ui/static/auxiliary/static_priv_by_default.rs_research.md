# Research: sources/rust/tests/ui/static/auxiliary/static_priv_by_default.rs

## Purpose
This UI test captures default item behavior, static item semantics for `static_priv_by_default`. The leading source comment states: these are public so the parent can re-export them. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 4 enums, 6 functions, 2 impls, 2 mods, 6 statics, 6 structs, 4 type aliass. Key names: `static private`, `static public`, `struct A`, `impl A`, `function foo`, `mod foo`, `static a`, `function b`, `struct c`, `enum d`, `type alias e`, `struct A`, `impl A`, `function foo`, and 16 more. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `foo`, `b`, `foo`, `reexported_b`, `b`, `k`.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_type = "lib"`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
