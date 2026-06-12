# Research: sources/rust/tests/ui/statics/auxiliary/static_fn_inline_xc_aux.rs

## Purpose
This UI test captures static item semantics, trait solving for `static_fn_inline_xc_aux`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 functions, 1 impl, 2 mods, 1 trait. Key names: `mod num`, `trait Num2`, `function from_int2`, `mod f64`, `impl crate::num::Num2 for f64`, `function from_int2`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `from_int2`, `from_int2`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
