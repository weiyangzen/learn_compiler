# Research: sources/rust/src/tools/clippy/clippy_lints/src/min_ident_chars.rs

## Purpose
Implements the `MIN_IDENT_CHARS` restriction lint, warning on identifiers whose textual length is at or below the configured threshold unless they are explicitly allowed, underscore-prefixed, generated, or outside the user's control.

## Important APIs/Data Structures
`MinIdentChars` stores `allowed_idents_below_min_chars` and `min_ident_chars_threshold` from `Conf`. `IdentVisitor` walks HIR identifiers. Helper functions include `is_ident_too_short`, `emit_min_ident_chars`, `opt_as_use_node`, `is_not_in_trait_impl`, and `get_param_name`.

## Control Flow
`check_item` and `check_trait_item` skip when the threshold is zero, then walk items with `IdentVisitor`. `check_trait_item` explicitly checks trait function argument names because declaration-only trait methods do not visit patterns. `check_pat` catches binding patterns. The visitor filters trait refs, plain imports, primitive/external paths, generic parameter uses, proc-macro identifiers, and trait-impl parameters matching the trait declaration before emitting.

## Dependencies
Depends on rustc HIR traversal, `LateContext`, `LintContext`, config from `clippy_config::Conf`, `FxHashSet`, and Clippy helpers for diagnostics and proc-macro detection.

## Integration Points
Registered via `impl_lint_pass!(MinIdentChars => [MIN_IDENT_CHARS])`; constructed with Clippy configuration and invoked as a late lint over HIR items, trait items, and patterns.

## Risks
Identifier ownership is subtle around imports, trait impls, async HIR owner nodes, generated code, and external definitions. Over-eager linting would be noisy, especially for conventional generic names or imported symbols.

## Test/Build Signals
Exercise config thresholds, allowed identifiers, imports with and without aliases, trait impl argument names, proc-macro output, generic params, const params, primitive paths, and async functions to guard the custom HIR node lookup.
