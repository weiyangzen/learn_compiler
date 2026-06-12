# Research: sources/rust/src/tools/clippy/clippy_lints/src/unnecessary_literal_bound.rs

## Purpose
This lint detects functions returning anonymous `&str` references when every return path produces a string literal, so the return type could be `&'static str`.

## Important APIs/Data Structures
The pass is `UnnecessaryLiteralBound`. Important helpers are `extract_anonymous_ref`, `is_str_literal`, `FindNonLiteralReturn`, `check_implicit_returns_static_str`, and `check_explicit_returns_static_str`.

## Control Flow
`check_fn` skips macro expansions and closures, requires an explicit return type of anonymous immutable `&str`, then verifies that explicit `return` expressions and the implicit tail return are all string literals. On success it suggests `&'static str`.

## Dependencies
It depends on HIR function bodies, AST literal kinds, primitive `str` resolution, HIR visitors, and Clippy suggestion diagnostics.

## Integration Points
This standalone `LateLintPass` operates on function hooks. It does not coordinate with the broader type lint pass.

## Risks
The implicit-return check is intentionally simple and only handles block tail expressions, so complex all-literal control flow may be missed. Future nonliteral returns would make the suggested signature wrong, as noted by lint documentation.

## Test/Build Signals
Tests should cover methods and free functions, explicit and implicit returns, nonliteral returns, closures skipped, macro spans, mutable references skipped, named lifetimes skipped, and primitive `str` recognition. Build risk is low to moderate around HIR visitor APIs.
