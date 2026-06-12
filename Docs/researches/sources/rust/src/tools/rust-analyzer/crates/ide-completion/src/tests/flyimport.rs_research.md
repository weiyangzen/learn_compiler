# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/flyimport.rs

## Purpose
This file tests import-on-the-fly completions: suggestions for items, traits, methods, macros, enum variants, attributes, and pattern names that are not currently in scope but can be imported or qualified. It focuses on fuzzy matching, ranking, edit generation, and context-specific omission.

## Important APIs/data structures
The helper `check_with_config` constructs a `CompletionContext`, inspects `CompletionAnalysis`, and manually invokes flyimport entry points. It matches `CompletionAnalysis::Name` for ident-pattern completion and `CompletionAnalysis::NameRef` for path, dot-access, and pattern contexts. It accumulates items in `crate::completions::Completions` and renders them with `render_completion_list`. Tests also use `CompletionConfig`, `NameContext`, `NameKind`, `NameRefKind`, `TEST_CONFIG`, `check_edit`, and `check_edit_with_config`.

## Control flow
Fixtures define one or more crates, dependencies, exported items, aliases, traits, and in-scope imports. The helper resolves the cursor into a completion analysis, dispatches to `import_on_the_fly_path`, `import_on_the_fly_dot`, or `import_on_the_fly_pat`, then snapshots the flyimport-only completion list. Edit tests pick a label and assert the inserted `use` item or qualified path.

## Dependencies
The tests depend on fixture crate graph support, HIR name resolution, trait solving, method receiver adjustment, macro namespace handling, rustdoc visibility attributes, stability filtering, and completion config options such as prefix matching and absolute-path preference. They also depend on the expected formatting of completion labels and source edits.

## Integration points
This suite connects completion analysis with auto-import discovery, import insertion, trait-method candidate search, pattern completions, aliases/re-exports, primitive modules, external crates, and excluded-trait policy. It is a direct guard for editor workflows where a user types an unresolved name and expects rust-analyzer to propose an importable symbol.

## Risks
Flyimport behavior is sensitive to ranking and duplicate suppression. Re-export aliases, items already in scope, trait methods behind deref/fundamental types, doc-hidden items, unstable APIs, and excluded traits can easily regress. Because the helper bypasses the full generic completion dispatcher and calls flyimport functions directly, it is precise for this subsystem but may miss interactions with other completion contributors.

## Test/build signals
The focused signal is running the `flyimport` test module in `ide-completion`. High-value regression names include `function_fuzzy_completion`, `trait_method_fuzzy_completion`, `does_not_propose_names_in_scope`, `prefix_config_usage`, `respects_doc_hidden`, `flyimport_pattern_*`, `re_export_aliased`, `excluded_via_attr`, and `trait_method_import_across_multiple_crates`.
