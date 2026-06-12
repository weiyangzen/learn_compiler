# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/renamed_function_params.rs

## Purpose
This file implements `RENAMED_FUNCTION_PARAMS`, which reports trait implementation method parameters whose names differ from the trait method declaration.

## Important APIs/Data Structures
`check_impl_item` is the entry point. `RenamedFnArgs` stores replacement `(Span, String)` edits and builds a `MultiSpan`. `RenamedFnArgs::new` compares default trait argument identifiers with current impl body parameter identifiers. `is_from_ignored_trait` checks configured trait exclusions.

## Control Flow
The checker only inspects non-expanded impl functions belonging to trait impls. It resolves the corresponding trait item, skips ignored traits, then zips default and current parameter identifiers. Names `_` and names starting with `_` are ignored. Any remaining name mismatch becomes a multipart suggestion to rename impl parameters back to the trait names.

## Dependencies
The implementation depends on HIR parent navigation, trait item resolution, `fn_arg_idents`, `hir_body_param_idents`, `DefIdSet` configuration, and rustc span diagnostics.

## Integration Points
`functions/mod.rs` calls this from `check_impl_item`, passing `trait_ids` resolved from `Conf::allow_renamed_params_for`.

## Risks
The lint assumes parameter list size alignment with a `debug_assert_eq`, and ignores underscore-like names to avoid intentional unused-parameter conventions. It does not analyze body references beyond producing rename suggestions, so applying suggestions could require user review in unusual macro or hygiene cases.

## Test/Build Signals
Tests should cover trait impl methods, ignored traits, `_` and `_name` parameters, multiple renamed parameters, macro-expanded impls, default trait methods with missing identifiers, and associated methods with self parameters.
