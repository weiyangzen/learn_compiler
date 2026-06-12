# Research: sources/rust-clippy/clippy_lints/src/unnecessary_literal_bound.rs

## Purpose
Defines `UNNECESSARY_LITERAL_BOUND`, suggesting `&'static str` when a function returning `&str` only returns string literals.

## Important APIs/Data Structures
Helpers include `extract_anonymous_ref`, `is_str_literal`, `FindNonLiteralReturn`, `check_implicit_returns_static_str`, and `check_explicit_returns_static_str`.

## Control Flow
`check_fn` skips expansions and closures, requires an anonymous immutable `&str` return type, then verifies explicit returns and the implicit tail expression are string literals before suggesting `&'static str`.

## Dependencies
Uses HIR function bodies/types/literals, primitive type resolution, visitor traversal, and `span_lint_and_sugg`.

## Integration Points
Registered as a late function lint over function declarations and bodies.

## Risks
The implicit-return check is intentionally simple and may miss more complex expression trees. Future non-literal returns may make the current signature choice deliberate.

## Test/Build Signals
Test literal-only functions, explicit `return`, mixed literal/non-literal returns, closures ignored, explicit lifetimes, mutable refs, non-`str` refs, and macro spans.
