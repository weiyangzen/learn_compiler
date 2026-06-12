# Research: sources/rust/tests/ui/statics/auxiliary/static-methods-crate.rs

## Purpose
This UI test captures static item semantics, trait solving for `static-methods-crate`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 impls, 1 trait. Key names: `trait read`, `function readMaybe`, `impl read for isize`, `function readMaybe`, `impl read for bool`, `function readMaybe`, `function read`.

## Control Flow
There is no conventional `main`; control flow is represented by item bodies such as `readMaybe`, `readMaybe`, `readMaybe`, `read`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `crate_name="static_methods_crate"`, `crate_type = "lib"`.

## Integration Points
This is an auxiliary crate source intended to be compiled for another UI test via an `aux-build` directive; its exported items form the integration boundary. It integrates with const evaluation, item initialization, linkage, and static safety checks.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
