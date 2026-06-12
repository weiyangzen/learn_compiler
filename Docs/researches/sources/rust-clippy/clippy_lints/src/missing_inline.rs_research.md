# Research: sources/rust-clippy/clippy_lints/src/missing_inline.rs

## Purpose
Implements `MISSING_INLINE_IN_PUBLIC_ITEMS`, a restriction lint requiring `#[inline]` on exported functions, methods, default trait methods, and trait method implementations where cross-crate inlining may matter.

## Important APIs/Data Structures
`MissingInline` is the lint pass. `check_missing_inline_attrs` checks an attribute slice for any `Inline` attribute and emits a lint on either a raw span or a HIR-associated span. `fn_is_externally_exported` suppresses cases where `#[inline]` is not appropriate.

## Control Flow
`check_item` skips external macros, proc-macro crates, and non-exported items. It lints exported free functions unless externally exported, and exported traits' default methods when they lack inline attributes. `check_impl_item` similarly skips macro/proc-macro contexts, requires exported impl items, accounts for trait visibility, then lints function-like impl items without inline attributes.

## Dependencies
The lint depends on rustc effective visibility, crate type metadata, HIR attributes, associated item containers, codegen function attributes, and Clippy diagnostics.

## Integration Points
It is registered with `declare_lint_pass!(MissingInline => [MISSING_INLINE_IN_PUBLIC_ITEMS])`. It integrates with public API visibility and codegen/export metadata to avoid inappropriate warnings.

## Risks
Inlining policy is project-specific; this restriction lint can be noisy. Exported-symbol detection suppresses functions where rustc would warn about inline. Trait/impl visibility logic is subtle and depends on effective visibility accuracy.

## Test/Build Signals
Tests should cover public/private free functions, default trait methods, trait impl methods for exported and non-exported types/traits, proc-macro crates, `#[inline]` variants, extern/no_mangle/exported functions, and macro expansions.
