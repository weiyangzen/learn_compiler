# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/special.rs

## Purpose
This file collects completion tests that do not fit a narrower category. It covers keyword-prefix behavior, prelude items and macros, doc-hidden filtering, associated items, macro path segments, type anchors, generated traits, colon-trigger behavior, doc aliases, signature rendering, underscore suppression, and const generic snippets.

## Important APIs/data structures
The file uses `expect_test::{Expect, expect}`, `ide_db::SymbolKind`, `CompletionItemKind`, and harness functions including `check`, `check_edit`, `check_no_kw`, `check_with_trigger_character`, and `do_completion_with_config`. The helper `check_signatures` compares reduced and full signature display modes for specific completion item kinds.

## Control flow
Tests invoke completions at targeted `$0` positions and compare snapshots or edits. Some cases use trigger characters, some inspect completion items programmatically through `do_completion_with_config`, and many assert filtering behavior for rustdoc attributes, public visibility, prelude availability, macro expansion, or doc aliases.

## Dependencies
The suite depends on nearly every completion subsystem: keyword completion, prelude import modeling, macro namespace resolution, associated item lookup, visibility/privacy, rustdoc attributes, doc alias indexing, trigger-character handling, signature formatting, and generic snippet rendering.

## Integration points
This file is a broad integration guard for cross-cutting completion behavior. It validates that completion results remain useful across ordinary paths, macro-generated items, associated items, external crate boundaries, and editor display configuration.

## Risks
Because the file aggregates special cases, failures may originate in unrelated subsystems. Snapshot churn can come from sorting, label formatting, or signature display rather than semantic changes. Doc alias and doc-hidden logic is particularly sensitive because aliases affect filtering/search while hidden items affect visibility. Trigger-character tests can regress if parser recovery changes how `:` and `::` are classified.

## Test/build signals
High-value signals include `completes_prelude`, `completes_prelude_macros`, `respects_doc_hidden`, associated item tests, `completes_macro_segment`, generated-trait macro tests, `completes_after_colon_with_trigger`, doc alias tests, `completion_filtering_excludes_non_identifier_doc_aliases`, `respects_full_function_signatures`, `skips_underscore`, `no_skip_underscore_ident`, and `fn_generic_params_const_param_snippet`.
