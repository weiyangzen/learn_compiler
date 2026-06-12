# Research: sources/rust/src/tools/rustfmt/src/utils.rs

## Purpose
Provides shared rustfmt formatting utilities for identifiers, visibility/restriction strings, keyword prefixes, attributes, skip detection, span helpers, newline/width calculations, trimming, and small AST predicates.

## Important APIs/Data Structures
Important APIs include `rewrite_ident`, `extra_offset`, `format_visibility`, `format_impl_restriction`, `format_coro`, `format_constness`, `format_safety`, `format_extern`, `ptr_vec_to_ref_vec`, `inner_attributes`, skip-annotation helpers, comment/source macros, line-width helpers, `colon_spaces`, trimming helpers, and `NodeIdExt`.

## Control Flow
Most functions are leaf helpers called from formatter modules. They convert AST enum state into textual prefixes, inspect snippets and attributes for skip markers, calculate visual widths with Unicode awareness, and normalize whitespace while preserving layout where requested.

## Dependencies
Depends on `rustc_ast`, `rustc_ast_pretty`, `rustc_span`, `unicode_width`, comment classifiers, `Config`, `StyleEdition`, `RewriteContext`, and `Shape`.

## Integration Points
Used broadly across visitor, item, type, expression, import, and comment formatting. It centralizes common rules so higher-level formatters can stay focused on AST-specific layout.

## Risks
Utility changes have wide blast radius. Risks include changing exact spacing strings, mishandling Unicode display width, skip-attribute compatibility, span arithmetic underflow, and altering newline normalization used by tests.

## Test/Build Signals
Signals are broad fixture diffs and the local unit tests for whitespace trimming. Any change here should be verified with a wide rustfmt test subset because downstream failures may appear far from the helper changed.
