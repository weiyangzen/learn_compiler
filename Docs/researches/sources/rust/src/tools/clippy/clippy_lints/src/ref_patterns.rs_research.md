# Research: sources/rust/src/tools/clippy/clippy_lints/src/ref_patterns.rs

## Purpose
Implements `REF_PATTERNS`, a restriction lint warning on use of `ref` pattern bindings.

## Important APIs/Data Structures
The pass checks AST `PatKind::Ident(BindingMode::REF, ..)` directly. It does not perform type or HIR analysis.

## Control Flow
`check_pat` emits a diagnostic for non-expanded `ref` identifier patterns and adds help suggesting `&` patterns or matching by reference for clarity.

## Dependencies
Uses rustc AST pattern and binding mode nodes plus Clippy diagnostic helpers.

## Integration Points
Runs as an early lint, so it sees source-level `ref` before HIR lowering. It is standalone and restriction-level.

## Risks
The lint is style-policy driven; `ref` can be valid and clear in some destructuring contexts. Macro filtering avoids reporting generated patterns.

## Test/Build Signals
Tests should cover `ref`, `ref mut`, nested patterns, macro expansions, non-ref identifiers, and examples where `&` matching is equivalent.
