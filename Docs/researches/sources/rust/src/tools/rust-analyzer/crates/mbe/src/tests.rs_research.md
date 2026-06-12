# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/tests.rs

## Purpose
This file contains focused unit tests for declarative macro parsing and expansion in the `mbe` crate. The tests exercise token mapping, edition-sensitive `expr` behavior, float/literal token handling, and recovery output.

## Important APIs and data structures
- `check_` builds a `DeclarativeMacro`, expands an argument token tree, optionally renders debug token-tree output, converts expansion output back to syntax, prettifies it, and compares with `expect-test`.
- `check` is the common wrapper for `macro_rules!` tests parsed as source files.
- Test cases include `unbalanced_brace`, `token_mapping_smoke_test`, `token_mapping_floats`, `expr_2021`, and `minus_belongs_to_literal`.

## Control flow
Each test parses the macro definition and invocation text into token trees with `syntax_bridge::parse_to_token_tree`, expands through `DeclarativeMacro::expand`, renders any expansion error, renders debug token-tree output when requested, converts the output token tree to a syntax node, prettifies it, and asserts the complete expected string.

## Dependencies
The file depends on `expect-test`, `span` IDs/anchors/context, `tt` text ranges, `syntax_bridge` parse/convert/prettify utilities, `salsa::DatabaseImpl`, and the local `DeclarativeMacro` API.

## Integration points
These tests sit at the boundary between token-tree parsing, macro matching, transcription, parser conversion, and pretty expansion output. They are the local regression suite for the files in `mbe/src`.

## Risks
Expected outputs are detailed and span-heavy, so intentional span or formatting changes can cause broad churn. The suite is focused rather than exhaustive; many macro expansion behaviors are noted as living in another crate. The helper defaults to function-like macro style, so attr/derive rule behavior has limited coverage here.

## Test/build signals
The file itself is the test signal for the `mbe` crate. Relevant commands are crate-level unit tests and any higher-level rust-analyzer macro expansion suites that include declarative macros.
