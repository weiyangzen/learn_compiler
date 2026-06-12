# Research: sources/rust/compiler/rustc_expand/src/stats.rs

## Purpose
This file records macro expansion size statistics for `-Zmacro-stats`. It measures macro inputs and expanded AST fragments after pretty-printing, accumulates usage counts, line counts, and byte counts by macro name and macro kind, and skips macro forms whose size would be noisy or separately accounted for.

## Important APIs and Data Structures
`MacroStat` stores `uses`, `lines`, and `bytes`. `elems_to_string` renders small vectors of AST nodes separated by newlines. `fragment_to_string` maps supported `AstFragment` variants to `pprust` pretty-printer output. Public update helpers are `update_bang_macro_stats`, `update_attr_macro_stats`, `update_derive_macro_stats`, and the shared `update_macro_stats`.

## Control Flow
Bang macro statistics first filter out `include!`, `include_bytes!`, and `include_str!` paths, then wrap the macro call in a dummy expression so it can be pretty-printed as input. Attribute macro statistics skip `derive` attributes because derives are measured separately, then combine the attribute string with the original annotatable item rendered as the expected fragment kind. Derive statistics synthesize a compact `#[derive(Name)]` input. All paths converge on `update_macro_stats`, which pretty-prints the output fragment, counts trimmed lines and bytes, and adds totals to `ecx.macro_stats[(name, macro_kind)]`.

## Dependencies
The file depends on `rustc_ast`, `rustc_ast_pretty::pprust`, `rustc_span` hygiene symbols and macro kinds, `smallvec`, `crate::base::{Annotatable, ExtCtxt}`, and `crate::expand::{AstFragment, AstFragmentKind}`.

## Integration Points
The expansion pipeline calls these helpers around bang, attribute, and derive macro expansion. The accumulated map lives on `ExtCtxt` and is keyed by pretty-printed path symbol plus `MacroKind`, making this file a measurement layer rather than a macro executor.

## Risks
The measurements depend on pretty-printer output, not raw source or actual token size, so formatting changes can alter reported numbers. Unsupported fragment variants are marked unreachable and require updates if macro expansion starts reporting new fragment kinds. Include macros and derive attributes are intentionally filtered to avoid misleading double-counting.

## Test/Build Signals
Useful signals include compiler tests for `-Zmacro-stats` output shape, macro expansion tests involving bang, attr, and derive macros, and build failures when `AstFragment` variants or pretty-printer function names change.
