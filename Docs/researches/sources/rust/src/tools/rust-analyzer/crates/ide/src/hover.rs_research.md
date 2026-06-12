# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/hover.rs

## Purpose

This file orchestrates rust-analyzer's hover feature. It chooses what code element a cursor or range refers to, resolves definitions or expression types, renders hover markup through the local `render` module, and attaches actions such as runnables, go to implementation, find references, and go to type.

## Important APIs/Data Structures

`HoverConfig` controls links, memory layout rendering, documentation, keyword hover, output format, associated item and field limits, substitution-type display limits, drop-glue display, and fixture handling. `SubstTyLen`, `MemoryLayoutHoverConfig`, `MemoryLayoutHoverRenderKind`, and `HoverDocFormat` model rendering options.

`HoverAction` represents editor actions: `Runnable`, `Implementation`, `Reference`, and `GoToType`. `HoverGotoTypeData` carries a rendered module path and navigation target. `HoverResult` contains final `Markup` plus actions. The main API is `pub(crate) fn hover(db, FileRange, config) -> Option<RangeInfo<HoverResult>>`.

## Control Flow

`hover` constructs `Semantics`, parses the file, determines edition and display target, then delegates to `hover_offset` for empty ranges or `hover_ranged` for selected ranges. Plain-text output is produced by stripping markdown at the end.

`hover_offset` picks the best cursor token, handles doc-comment links and implicit format arguments first, then maps string fixtures into virtual files when applicable. It descends into macros, ranks descended tokens against the original token, and tries lint hovers, macro-call arm information, definition hovers, keyword hovers, underscore hovers, rest-pattern hovers, call-expression type hovers, closure hovers, and literal hovers. Multiple hover results are deduplicated and merged with separators.

`hover_ranged` finds the covered expression or pattern and renders specialized try/deref/string-fixture hovers before falling back to type information. `hover_for_definition` computes definition type, notable traits, substitution types, rendered markup, processed doc links, and action list. Action helpers derive implementation/reference/runnable/go-to-type actions and `dedupe_or_merge_hover_actions` keeps action output compact.

## Dependencies

The file depends on HIR `Semantics`, `Definition`, type APIs, notable traits, source lookup, and display targets. It depends on `ide_db` token ranking, famous definitions, fixture upmapping, and definition classifiers. Rendering is delegated to the sibling `hover::render` module, while tests live in the sibling `hover::tests` module declared here but not contained in this file. It also integrates with `doc_links`, `markdown_remove`, `markup`, `navigation_target`, and `runnables`.

## Integration Points

Hover is a high-level IDE API returning `RangeInfo<HoverResult>`. It bridges semantic resolution, rendered documentation/type markup, code actions, fixture virtual-file support, and navigation targets. Actions connect hover output to run/debug support, implementation navigation, reference search, and type navigation.

## Risks

Hover behavior depends on token ranking and macro descent order; small changes can alter which definition or syntax fallback wins. Rendering is delegated, so this file must pass correct context such as substitutions, macro arm index, famous defs, notable traits, edition, and display target. Merging multiple hovers can duplicate or hide actions if deduplication misses a new variant. Fixture upmapping and macro-generated definitions require careful file/range handling to avoid actions that point outside the user's source file.

## Test/Build Signals

This file declares `mod tests`, so hover tests are split into a sibling module rather than embedded in the same file. Within this file, behavior is structured for testability through `hover`, `hover_for_definition`, and action helpers. Build signals include successful compilation against the render module and the many imported IDE/HIR APIs; behavioral signals come from the external hover test module and from shared fixture/upmapping paths exercised by related goto and hover tests.
