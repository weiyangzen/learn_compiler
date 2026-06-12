# Research: sources/rust-clippy/clippy_lints/src/needless_arbitrary_self_type.rs

## Purpose
Implements `NEEDLESS_ARBITRARY_SELF_TYPE`, warning when a receiver is written as `self: Self`, `self: &Self`, or similar forms that can be written with normal receiver syntax.

## Important APIs/Data Structures
`NeedlessArbitrarySelfType` is an early lint pass. `Mode` distinguishes value receivers from reference receivers with an optional lifetime.

## Control Flow
`check_param` filters to user-written `self` parameters. It matches either `self: Self` with a binding-mode-derived mutability or `self: &'lt Self` with reference mutability. If the path is exactly `Self`, it emits a multipart suggestion removing the explicit type and, for reference receivers, adding the appropriate `&`, lifetime, and `mut` prefix before `self`.

## Dependencies
The lint depends on rustc AST parameter, pattern, type, lifetime, and binding-mode structures plus snippet extraction for named lifetimes.

## Integration Points
Registered through `declare_lint_pass!` and run early because receiver syntax is syntactic. It handles expanded lifetimes cautiously by using a placeholder when needed.

## Risks
Applicability can drop to `HasPlaceholders` for expanded lifetime names. The lint only targets direct `Self` paths, not arbitrary aliases or wrapper receiver types.

## Test/Build Signals
Tests should cover `self: Self`, `self: &Self`, `self: &'a mut Self`, mutable value self, macro-generated params, non-`Self` arbitrary self types, and lifetime expansion cases.
