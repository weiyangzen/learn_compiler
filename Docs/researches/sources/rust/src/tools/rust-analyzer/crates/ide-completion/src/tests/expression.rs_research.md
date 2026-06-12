# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/expression.rs

## Purpose
This file is the broad expression-completion regression suite for `ide-completion`. It validates what rust-analyzer offers inside function bodies, blocks, match arms, loops, initializers, macro-expanded expression fragments, method calls, paths, `if`/`else` gaps, format arguments, and ambiguous parse contexts.

## Important APIs/data structures
The tests use `expect_test::{Expect, expect}` and the local test harness APIs `check`, `check_edit`, `check_edit_with_config`, `check_with_base_items`, and `completion_list_with_config`. The local `check_with_config` builds a `CompletionConfig`, prefixes snippets with `BASE_ITEMS_FIXTURE`, obtains a rendered completion list, and compares it to an `Expect`. Configuration-sensitive tests exercise `CompletionConfig` and `AutoImportExclusionType`.

## Control flow
Each test creates a Rust fixture containing `$0` as the completion point. The harness builds an in-memory database, computes completions for that position, renders them, and compares the rendered output or applied edit. The suite is organized as many small cases: base expression names, snippet suggestions, field/method lookup, enum variants, trait method exclusion, unstable item filtering, doc-hidden/deprecated filtering, macro resilience, and parser recovery around incomplete expressions.

## Dependencies
The file depends on the `ide-completion` test module for fixture parsing, completion execution, edit application, and rendering. It also depends indirectly on HIR type inference, name resolution, macro expansion, proc macro fixtures, standard/prelude fixtures, and stability metadata because many tests assert semantic filtering rather than simple syntax matching.

## Integration points
These tests protect the expression completion pipeline that backs editor completions in bodies and expression-like macro contexts. They integrate with auto-import exclusion, trait method lookup, path completion, snippet generation, rustdoc attributes, deprecation flags, `format_args` handling, and recovery for incomplete code typed by users.

## Risks
The file is large and mixes unrelated expression scenarios, so changes to rendering, sorting, snippet labels, parser recovery, or fixture base items can cause wide snapshot churn. Several tests rely on subtle semantic behavior, such as excluding trait methods unless explicitly requested, preserving inherent methods, and hiding synthetic identifiers. Macro and ambiguous-expression tests are especially vulnerable to parser or expansion changes.

## Test/build signals
The primary signal is the rust-analyzer `ide-completion` test suite, where each `#[test]` compares an `expect!` snapshot or edit result. Useful focused signals include tests named around `else_completion_after_if`, `excluded_trait_method_*`, `inside_format_args_completions_work`, ambiguous expression regressions, and unstable item filtering.
