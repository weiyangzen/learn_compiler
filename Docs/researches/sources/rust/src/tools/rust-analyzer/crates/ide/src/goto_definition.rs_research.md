# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/goto_definition.rs

## Purpose

This file implements the central "Go to Definition" IDE feature. It resolves the token under the cursor to one or more definitions, with extensive special handling for Rust syntax, macro expansions, doc links, implicit format arguments, control-flow keywords, included files, operators, associated items, and common trait conversion patterns.

## Important APIs/Data Structures

The main configuration type is `GotoDefinitionConfig<'a>`, currently carrying `RaFixtureConfig` for virtual fixture-file handling. The main API is `pub(crate) fn goto_definition(db, FilePosition, config) -> Option<RangeInfo<Vec<NavigationTarget>>>`.

Important helper APIs include `goto_question_mark_conversions`, `find_definition_for_known_blanket_dual_impls`, `find_definition_for_comparison_operators`, `try_lookup_include_path`, `try_lookup_macro_def_in_macro_use`, `try_filter_trait_item_definition`, `handle_control_flow_keywords`, `find_fn_or_blocks`, `find_branch_root`, and the navigation constructors `def_to_nav` and `expr_to_nav`.

## Control Flow

The entry point builds `Semantics`, parses the file, picks the best cursor token with keyword/operator-aware ranking, and first handles doc-comment links. It then checks implicit format-args templates, control-flow keywords, and macro-descended tokens.

For descended tokens, it attempts high-value special cases before generic classification: dual trait impls such as `Into` to `From`, comparison operators to primary trait methods, `?` conversions to `From::from`, fixture string remapping, include path lookup, and macro definition lookup inside macro uses. Generic identifier handling uses `IdentClass::classify_node`, converts definitions to navigation targets, resolves `extern crate` to crate roots, and maps non-function associated const/type definitions in impls back to their trait items where appropriate.

Control-flow keyword navigation produces synthetic expression navigation targets for function/closure/block exits, branch roots, and break/continue targets. These helpers are also exported within the crate for highlight-related behavior.

## Dependencies

The implementation is tightly coupled to HIR semantics (`Semantics`, `Definition`, `AssocItem`, `CallableKind`, `ModuleDef`, `FamousDefs`) and `ide_db` helpers (`pick_best_token`, `IdentClass`, `RootDatabase`, fixture upmapping, source database path resolution). It uses syntax AST casts extensively and relies on `navigation_target` utilities to convert original or macro-expanded ranges back to user files.

## Integration Points

This is the fallback and shared foundation for related navigation features. `goto_declaration` calls it when declaration-specific logic yields no result, and `highlight_related` reuses `find_fn_or_blocks` and `find_branch_root` to ensure navigation and highlighting agree on control-flow scopes. It also integrates with doc-link resolution, `Analysis::from_ra_fixture`, include-like macro path resolution, and editor-facing `NavigationTarget` metadata.

## Risks

This file has a large behavioral surface and many semantic special cases. Macro upmapping and include-like expansion handling can produce wrong user-file ranges if HIR file IDs are misinterpreted. Trait special cases depend on famous defs and solver behavior, so changes in trait resolution can affect navigation for operators, `?`, `into`, `try_into`, `parse`, and `to_string`. Control-flow keyword navigation creates synthetic targets, so range regressions can affect editor reference workflows even when normal identifier navigation still works.

## Test/Build Signals

The embedded test module is extensive and covers ranges, modules, includes, extern crates, associated items, impl trait associated types, lifetimes, macro calls, derive-generated code, operators, deref/index/try/await behavior, trait conversion special cases, keyword/control-flow navigation, format args, and unresolved paths. Tests compare exact navigation ranges or target names and include unresolved checks, making this one of the strongest IDE behavior regression suites in the subset.
