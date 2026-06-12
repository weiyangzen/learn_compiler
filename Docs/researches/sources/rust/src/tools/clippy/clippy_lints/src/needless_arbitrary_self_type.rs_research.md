# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_arbitrary_self_type.rs

## Purpose
Implements `NEEDLESS_ARBITRARY_SELF_TYPE`, simplifying receiver parameters such as `self: Self` or `self: &Self`.

## Important APIs/Data Structures
`Mode` records whether the explicit type is by value or by reference with an optional lifetime. The pass inspects AST `Param`, binding modes, `TyKind::Path`, `TyKind::Ref`, and `Self` path segments.

## Control Flow
`check_param` skips non-self parameters and expansions. It matches explicit `Self` receiver types by value or reference, computes the span from `self` through its type, then emits multipart suggestions removing the explicit type and, for references, adding `&`, `&mut`, or a lifetime-bearing prefix before `self`.

## Dependencies
Uses rustc AST parameter/type/pattern structures, `EarlyContext`, snippet extraction for lifetimes, mutability formatting helpers, and diagnostics.

## Integration Points
Registered as an early lint pass with `declare_lint_pass!`; it operates before type checking because the pattern is syntactic.

## Risks
Generated lifetime names can come from expansion; the code downgrades applicability and uses `'_` placeholders. It only handles direct `Self`, not arbitrary smart-pointer receiver types.

## Test/Build Signals
Tests should cover `self: Self`, `mut self: Self`, `self: &Self`, `self: &'a mut Self`, macro lifetimes, non-self params, non-`Self` arbitrary receiver types, and expansion spans.
