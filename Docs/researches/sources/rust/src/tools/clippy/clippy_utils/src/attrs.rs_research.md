# Research: sources/rust/src/tools/clippy/clippy_utils/src/attrs.rs

## Purpose
This module contains utility functions for Clippy and rustc attributes, including built-in Clippy attribute lookup, proc-macro/doc-hidden checks, non-exhaustive detection, `cfg` source scanning, and a stack for scoped numeric attribute limits.

## Important APIs/Data Structures
Key APIs are `get_builtin_attr`, `get_unique_builtin_attr`, `is_proc_macro`, `is_doc_hidden`, `has_non_exhaustive_attr`, `span_contains_cfg`, and `LimitStack`. `LimitStack` tracks a default `u64` and a stack of active overrides.

## Control Flow
`get_builtin_attr` filters attributes with a `clippy::` path, emits errors for unknown built-ins, and emits a deprecation suggestion for `cyclomatic_complexity`. `get_unique_builtin_attr` reports duplicates. `span_contains_cfg` tokenizes source text and searches for `#[cfg`. `LimitStack` pushes and pops parsed numeric values through `parse_attrs`.

## Dependencies
The module uses rustc attribute extensions, lexer tokens, HIR attribute queries, session diagnostics, `SpanRangeExt`, `tokenize_with_text`, and `sym`.

## Integration Points
Clippy lints use these helpers to parse `#[clippy::...]` attributes consistently and to respect public API markers like `#[non_exhaustive]` and `#[doc(hidden)]`.

## Risks
Source-text scanning for `cfg` is lexical and depends on span availability. `LimitStack` relies on balanced push/pop; its `Drop` debug assertion catches leaks in debug builds.

## Test/Build Signals
Tests should cover unknown and deprecated Clippy attributes, duplicate detection, bad numeric values, `cfg` text recognition with comments/whitespace, and balanced limit stack use.
