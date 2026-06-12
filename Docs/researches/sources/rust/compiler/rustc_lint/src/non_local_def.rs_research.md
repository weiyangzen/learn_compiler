# Research: sources/rust/compiler/rustc_lint/src/non_local_def.rs

## Purpose

`non_local_def.rs` implements the `non_local_definitions` late lint. It warns about `impl` blocks and exported `macro_rules!` definitions nested inside expression-containing bodies when those definitions are not local to the same nesting level as the relevant trait or type.

## Important APIs and Data Structures

`NonLocalDefinitions` stores `body_depth` to know whether traversal is inside a body. `PathCollector` gathers HIR paths from impl self types and trait refs. Helpers include `path_has_local_parent`, `did_has_local_parent`, `peel_parent_while`, `path_span_without_args`, and `path_name_to_string`. Diagnostics use `NonLocalDefinitionsDiag` and `NonLocalDefinitionsCargoUpdateNote`.

## Control Flow

`check_body` increments depth and `check_body_post` decrements it. `check_item` returns at top level, ignores selected top-level anonymous const cases, then handles `impl` and `#[macro_export]` macro items. For impls, it collects self/trait paths, removes type parameters, computes transparent parents across modules and anonymous consts, and skips linting if any referenced type/trait is local to the impl's parent. Otherwise it builds a `MultiSpan`, optional cargo-update note, optional const-anon suggestion, doctest help, and macro-origin note.

## Dependencies

It depends on HIR items, intravisit traversal, definition kinds, parents, local crate checks, macro expansion metadata, environment variables, and cargo invocation detection.

## Integration Points

This late lint relies on compiler traversal order around bodies. It also integrates with macro expansion diagnostics and rustdoc doctest detection.

## Risks

The parent-peeling rules are subtle. Anonymous consts, nested modules, doctests, and macro-generated impls can cause false positives or missed lints. The file explicitly notes nested modules in bodies are unresolved.

## Test/Build Signals

Build catches HIR and DefId API drift. UI tests should cover nested impls, local trait/type exemptions, anonymous const compatibility, exported macros in bodies, macro-origin notes, doctests, and cargo-update notes.
