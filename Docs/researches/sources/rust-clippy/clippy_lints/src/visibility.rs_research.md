# Research: sources/rust-clippy/clippy_lints/src/visibility.rs

## Purpose

`visibility.rs` implements three early style/restriction lints for restricted visibility syntax: `NEEDLESS_PUB_SELF`, `PUB_WITH_SHORTHAND`, and `PUB_WITHOUT_SHORTHAND`.

## Important APIs and Data Structures

- `Visibility` is an `EarlyLintPass`.
- The pass matches AST `VisibilityKind::Restricted`.
- `is_from_proc_macro()` uses source text to avoid spans not beginning with `pub`.

## Control Flow

For each non-external-macro item with restricted visibility, `check_item()` reports `pub(self)` or `pub(in self)` as needless. It then enforces either shorthand or non-shorthand form: `pub(in super/self/crate)` can be rewritten as `pub(super/self/crate)`, while shorthand `pub(...)` can be rewritten as `pub(in ...)`. All suggestions use the restricted visibility span.

## Dependencies

The lint depends on AST item visibility structures, keyword symbols for `self`, `super`, and `crate`, source-text checks, and diagnostic suggestion APIs.

## Integration Points

As an early lint, it works directly on source syntax before HIR lowering. It integrates with Clippy's style and restriction lint groups and can provide machine-applicable visibility rewrites.

## Risks

The `is_from_proc_macro()` heuristic is source-text based and may skip unusual formatting or generated spans. The two shorthand consistency lints are mutually opposite configuration choices, so enabling both can produce contradictory diagnostics. `pub(self)` removal is safe only when span boundaries are correct.

## Test and Build Signals

Tests should cover `pub(self)`, `pub(in self)`, `pub(super)`, `pub(in super)`, `pub(crate)`, `pub(in crate)`, module paths beyond keywords, macro/proc-macro spans, and combined lint configurations. Build signals include AST visibility API stability.
