# Research: sources/rust/src/tools/clippy/clippy_lints/src/use_self.rs

## Purpose
This file implements `USE_SELF`, a nursery lint that suggests replacing repeated concrete self-type names with `Self` inside applicable impls and, when configured, recursive type definitions.

## Important APIs/Data Structures
- `UseSelf` stores MSRV, a `StackItem` stack, and the `recursive_self_in_type_definitions` config.
- `StackItem::Check` carries the active impl/item `LocalDefId` and HIR type nodes to skip.
- `SkipTyCollector` records nested type nodes that must not be linted in trait impl method signatures.
- Helpers `check_path`, `lint_path_to_variant`, `same_lifetimes`, and `ty_is_in_generic_args` constrain suggestions.

## Control Flow
`check_item` pushes a checking context for non-expanded impls with path self types, and optionally structs/enums for recursive type definitions. `check_impl_item` augments skip sets for trait impl method signatures where replacing types would not match the trait contract. `check_ty`, `check_expr`, and `check_pat` compare encountered types or constructors against the active self type, then suggest `Self` when MSRV and lifetime checks pass. Stack entries are popped at item/impl-item exit.

## Dependencies
The lint uses Clippy config/MSRV utilities, proc-macro detection, type comparison helpers, rustc HIR visitors, HIR type extraction, typeck results, trait method signatures, and rustc_middle type walking.

## Integration Points
It is tightly integrated with rustc's impl and trait metadata to avoid changing trait signatures incorrectly. MSRV gating uses the `TYPE_ALIAS_ENUM_VARIANTS` capability for `Self` in variant/type contexts.

## Risks
False positives can occur if lifetime or generic argument equivalence is misjudged, so the lint includes explicit lifetime checks and const-generic skip logic. The known limitation is missed function bodies in trait implementations.

## Test/Build Signals
Tests should cover inherent impls, trait impls, associated function returns, constructors, enum variants, patterns, recursive definitions under config, const generics, lifetime elision, and MSRV gating. Build failures would likely come from trait signature or HIR generic API changes.
