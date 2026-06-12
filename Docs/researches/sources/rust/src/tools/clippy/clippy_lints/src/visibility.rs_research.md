# Research: sources/rust/src/tools/clippy/clippy_lints/src/visibility.rs

## Purpose
This file implements visibility-style lints for restricted public visibility syntax: `NEEDLESS_PUB_SELF`, `PUB_WITH_SHORTHAND`, and `PUB_WITHOUT_SHORTHAND`.

## Important APIs/Data Structures
- `Visibility` is an early lint pass.
- The pass inspects AST `VisibilityKind::Restricted` with its path and shorthand flag.
- `is_from_proc_macro` checks whether source text begins with `pub` to avoid proc-macro output.

## Control Flow
For each non-external-macro item with restricted visibility, the pass emits `NEEDLESS_PUB_SELF` for `pub(self)` or `pub(in self)`. It emits `PUB_WITHOUT_SHORTHAND` when `pub(in super/self/crate)` could use shorthand, and `PUB_WITH_SHORTHAND` when shorthand visibility should use `in` for consistency. Suggestions replace or remove the visibility span.

## Dependencies
It uses rustc AST item/visibility structures, early lint context, source-span checks, `kw` symbols, and Clippy diagnostics.

## Integration Points
The lint runs early because visibility syntax is directly represented in the AST. It is independent of type checking and focuses on source formatting/style contracts.

## Risks
Span suggestions depend on the source being literal Rust code, so proc-macro output is skipped. Restriction lints can conflict by configuration if both shorthand and non-shorthand preferences are enabled.

## Test/Build Signals
Tests should cover `pub(self)`, `pub(in self)`, `pub(super)`, `pub(in super)`, `pub(crate)`, `pub(in crate)`, module paths, macro-generated visibility, and nested item spans. Build signals include AST visibility representation changes.
