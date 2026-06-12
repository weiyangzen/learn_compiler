# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/ref_option.rs

## Purpose
This file implements `REF_OPTION`, warning on function signatures that use `&Option<T>` where `Option<&T>` is usually more idiomatic and flexible.

## Important APIs/Data Structures
`check_ty` recognizes immutable references to `Option<T>` where `T` is not already a reference and constructs replacement text. `check_fn_sig` checks all input parameters plus the return type. Public entry points are `check_fn` and `check_trait_item`.

## Control Flow
For ordinary functions, the pass skips exported APIs when `avoid_breaking_exported_api` is enabled, skips external macro spans, skips trait implementation items, obtains the type-level function signature, and checks the HIR signature. Closure handling computes the parameter/return span and extracts the closure signature from typeck results. Trait items are checked directly unless exported API avoidance applies.

## Dependencies
The module uses `option_arg_ty`, rustc `FnSig`, HIR type paths, source snippets, proc-macro detection, and effective visibility. Suggestions are multipart and marked `Applicability::Unspecified`.

## Integration Points
`functions/mod.rs` calls `check_fn` from the general function hook and `check_trait_item` from trait-item hooks. The lint integrates with Clippy configuration through the `avoid_breaking_exported_api` flag.

## Risks
The suggestion only changes the signature and cannot update call sites or function bodies. It intentionally avoids mutable references, already-reference option payloads, proc macros, external macros, and trait impl items. HIR path-shape assumptions may miss type aliases or more complex syntactic forms.

## Test/Build Signals
Tests should cover parameters, return types, lifetimes, empty lifetime snippets, closures, trait declarations, exported API suppression, proc macros, type aliases, `Option<&T>`, `&mut Option<T>`, and generated code.
