# Research: sources/rust-bindgen/bindgen/ir/comment.rs

## Purpose

This file normalizes C and C++ comment syntax into text suitable for generated Rust documentation comments. It strips comment delimiters and common leading markers while preserving the comment body.

## Important APIs/Data Structures

- `Kind` classifies recognized comments as `SingleLines` or `MultiLine`.
- `preprocess(comment: &str) -> String` is the public entry point.
- `kind`, `preprocess_single_lines`, and `preprocess_multi_line` implement detection and normalization.

## Control Flow

`preprocess` detects the comment kind by prefix: comments starting with `/*` use the multiline path, comments starting with `//` use the single-line path, and all other text is returned unchanged. Single-line processing splits into lines, trims surrounding whitespace, removes leading slashes, and joins with newlines. Multiline processing strips outer slash/star terminators, trims leading `*` and `!` per line, drops initial empty lines, removes one trailing empty line, and joins with newlines.

## Dependencies

This file has no project dependencies and only uses standard string operations. It is intentionally small and independent of clang wrappers.

## Integration Points

Field documentation in `comp.rs` calls `ctx.options().process_comment`, which can use this preprocessing behavior when generated comments are enabled. Other IR/codegen paths can normalize raw clang comments before emitting Rust doc text.

## Risks

- The parser is prefix-based and does not validate full comment syntax; malformed comments may be partially stripped.
- Single-line processing trims each line before removing slashes, so exact leading whitespace is not fully preserved.
- Multiline processing removes leading `!`, which is useful for Doxygen-style comments but could be surprising for literal text.

## Test/Build Signals

The local tests cover kind detection, empty comments, single-line variants, and multiline blocks with leading stars. Focused validation is the in-file unit test module; broader validation is generated documentation output in bindgen tests.
