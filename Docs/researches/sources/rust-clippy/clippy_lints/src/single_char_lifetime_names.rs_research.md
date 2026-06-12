# Research: sources/rust-clippy/clippy_lints/src/single_char_lifetime_names.rs

## Purpose
Implements the `SINGLE_CHAR_LIFETIME_NAMES` restriction lint. It warns on lifetime generic parameters with short, single-character-style names such as `'a`, encouraging more descriptive lifetime names.

## Important APIs/Data Structures
The lint is an `EarlyLintPass` declared with `declare_lint_pass!`. It inspects `rustc_ast::ast::GenericParam` and `GenericParamKind::Lifetime`.

## Control Flow
`check_generic_param` returns early for parameters from external macros. For lifetime parameters, it ignores placeholders and warns when `param.ident.as_str().len() <= 2`, which covers apostrophe plus one character in the source representation.

## Dependencies
It depends only on AST-level generic parameter information, source-map macro checks, and Clippy diagnostics. Because it is an early lint, it does not need type checking or HIR resolution.

## Integration Points
The lint plugs into the early lint framework and can be allowed at any generic parameter span. It emits help text rather than a concrete rename suggestion because renaming a lifetime requires coordinated edits across all uses.

## Risks
This is intentionally opinionated and conflicts with common Rust idioms and teaching material. It cannot infer whether a short name is obvious in context.

## Test/Build Signals
No inline tests are present. Behavioral coverage should come from UI tests covering normal lifetimes, placeholder lifetimes, macro expansions, and allowed spans.
