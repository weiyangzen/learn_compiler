# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/use_tree.rs

## Purpose
This file tests completion inside `use` trees. It validates suggestions at the start of a use item, inside nested brace trees, after qualified prefixes, across `self`/`super`/`crate`/external crate paths, in `pub use` visibility contexts, and with stability/doc-hidden filtering.

## Important APIs/data structures
The tests use `expect_test::expect` and `crate::tests::check`. Fixtures exercise Rust use-tree syntax including grouped imports, nested groups, absolute paths, wildcard-adjacent use trees, enum variants in paths, `pub use`, visibility depth, and partial identifiers such as `impl$0`.

## Control flow
Each test creates an incomplete `use` statement with `$0`, runs completion, and compares the rendered candidates. The suite moves from simple starts to nested and deeply nested groups, then qualified prefixes and public re-export-specific cases.

## Dependencies
The file depends on parser recovery for incomplete use trees, module and external crate resolution, enum variant path resolution, visibility-aware suggestions, keyword/snippet filtering in use contexts, stability metadata, and rustdoc hidden filtering.

## Integration points
Use-tree completion integrates import-path resolution with editor import editing. It protects behavior for grouped imports, re-exports, absolute imports, and module-relative navigation with `self`, `super`, and `crate`.

## Risks
Use trees have recursive syntax, so depth calculations for `super` and grouped imports can regress. The current-use suppression case prevents suggesting names from the import being edited, which is easy to break with resolver changes. Snippet contributors must not leak expression/function snippets into use paths, as covered by the `impl` prefix test.

## Test/build signals
Key tests are `use_tree_completion`, `use_tree_start`, `use_tree_start_abs`, `dont_complete_current_use`, `nested_use_tree`, `deeply_nested_use_tree`, qualified use tree tests, `extern_crate_qualified_use_tree`, `pub_use_tree`, `pub_suggest_use_tree_super_acc_to_depth_in_tree`, `impl_prefix_does_not_add_fn_snippet`, stable/nightly use-tree tests, and `use_tree_doc_hidden`.
