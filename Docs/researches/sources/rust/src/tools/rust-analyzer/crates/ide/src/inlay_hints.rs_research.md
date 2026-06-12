# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints.rs

## Purpose

This file is the root implementation and public data model for rust-analyzer inlay hints in the `ide` crate. It exposes APIs to compute all inlay hints for a file or resolve a previously returned hint, walks the syntax tree, delegates feature-specific hint generation to submodules, and defines the configuration and result structures consumed by clients.

The supported feature families include local type hints, parameter-name hints, const/lifetime/type generic parameter hints, chaining hints, adjustment/reborrow hints, closure return and capture hints, binding-mode hints, lifetime elision hints, discriminant hints, implicit drop/static hints, implied `dyn` hints, closing-brace hints, extern unsafety hints, range-exclusive hints, and fixture-specific hints.

## Important APIs and Data Structures

- `pub(crate) fn inlay_hints(db, file_id, range_limit, config) -> Vec<InlayHint>` is the main entry point. It parses a file, walks syntax preorder, delegates to hint producers, and filters results to `range_limit` when supplied.
- `pub(crate) fn inlay_hints_resolve(db, file_id, resolve_range, hash, config, hasher) -> Option<InlayHint>` recomputes hints around a resolve range and returns the one whose hash matches a client-provided unresolved hint.
- `InlayHintsConfig<'a>` is the central feature switchboard. It controls rendering details, enabled hint categories, maximum label length, lazy resolution fields, closure display style, fixture config, and text-edit/tooltip/location resolution behavior.
- `InlayFieldsToResolve` maps client capability field names such as `textEdits`, `tooltip`, `label.tooltip`, and `label.location` to lazy-resolution booleans.
- `InlayHint` is the client-facing result. It stores the source `range`, `position` before/after the range, padding, `InlayKind`, `InlayHintLabel`, optional lazy `text_edit`, and optional `resolve_parent` range.
- `InlayHintLabel` and `InlayHintLabelPart` support multi-part labels with optional linked source locations and tooltips, enabling clients to navigate or hover individual label spans.
- `LazyProperty<T>` represents either an already computed payload or a value intentionally deferred until hint resolution.
- `InlayHintLabelBuilder` implements `fmt::Write` and `HirWrite` so HIR type display can produce label parts with source links.
- `label_of_ty`, `hint_iterator`, and `ty_to_text_edit` are shared helpers for rendering types, special-casing iterator labels, and constructing edits that materialize hinted types into source.

## Control Flow

`inlay_hints` runs as follows:

1. Create `Semantics` from `RootDatabase`, attach the first edition to `FileId`, parse the file, and take its syntax root.
2. Initialize an output vector and return early if no semantic scope is available for the file.
3. Build `FamousDefs` from the crate scope and compute a `DisplayTarget`.
4. Create an `InlayHintCtx`, then walk the syntax tree with `file.preorder()`.
5. If `range_limit` is present, skip subtrees whose entered node does not intersect the range.
6. Pass each `WalkEvent` through `handle_event`, which updates context stacks and returns nodes on enter events only.
7. For each entered node, call `hints`, which dispatches to feature-specific modules based on AST node type.
8. If a `range_limit` was provided, retain only hints whose full hint range is contained in that range.

`handle_event` maintains traversal context. Entering any node with generic params pushes visible lifetime parameter names to `ctx.lifetime_stacks`; leaving such a node pops them. Entering and leaving `ast::ExternBlock` updates `ctx.extern_block_parent`.

`hints` first offers every node to `closing_brace::hints`, then checks generic arguments for `generic_param::hints`. It then uses `match_ast!` to route expressions, patterns, items, types, and generic param lists:

- Expressions route to chaining, adjustment, call/method parameter-name hints, closure capture/return hints, range-exclusive hints, and ra-fixture literal hints.
- Patterns route to binding-mode, binding-pattern type hints, and range-exclusive hints.
- Items route function implicit-drop, extern-block function/static unsafety, lifetime elision, implicit static/const, enum discriminants, and extern-block hints.
- Types route function pointer/path lifetime hints, implied `dyn` hints, and placeholder type hints.
- Generic param lists route to bounds hints.

`inlay_hints_resolve` mirrors the traversal but skips subtrees outside `resolve_range`, then hashes each candidate hint with the caller-supplied `hasher` and returns the matching hint.

## Dependencies

Internal inlay hint producers are declared as sibling modules: `adjustment`, `bind_pat`, `binding_mode`, `bounds`, `chaining`, `closing_brace`, `closure_captures`, `closure_ret`, `discriminant`, `extern_block`, `generic_param`, `implicit_drop`, `implicit_static`, `implied_dyn_trait`, `lifetime`, `param_name`, `placeholders`, `ra_fixture`, and `range_exclusive`.

The file depends heavily on rust-analyzer semantic and syntax infrastructure:

- `hir` provides `Semantics`, type display traits, `FamousDefs` integration inputs, closure style, visibility, generic/module definitions, and display targets.
- `ide_db` provides `RootDatabase`, `FileRange`, `TextEdit`, `TextEditBuilder`, fixture config, and hash sets.
- `syntax` provides AST nodes, syntax walking, `TextRange`, `TextSize`, `SmolStr`, and `match_ast!`.
- `itertools`, `either`, `smallvec`, `stdx::never`, and `macros::UpmapFromRaFixture` support formatting, enum routing, compact label storage, internal invariant reporting, and fixture upmapping.

## Integration Points

- The `Analysis::inlay_hints` layer can call `inlay_hints` to produce LSP-style hint data for a file and optional range.
- The `Analysis::inlay_hints_resolve` layer can call `inlay_hints_resolve` when clients request lazy fields such as text edits, tooltips, commands, or label locations.
- `InlayFieldsToResolve::from_client_capabilities` is the bridge between client capability strings and rust-analyzer lazy computation policy.
- `InlayHintLabelBuilder` integrates HIR type rendering with IDE navigation by converting `ModuleDefId` and `GenericParamId` display spans into `FileRange` links through `TryToNav`.
- `ty_to_text_edit` integrates hints with source-edit workflows by producing `TextEdit` values that insert inferred type source code at a specific offset.
- The embedded `#[cfg(test)] mod tests` provides shared test configs and assertion helpers used by inlay hint submodule tests.

## Risks

- The traversal is syntax-first even though some hints are semantic. The file includes a FIXME noting that HIR traversal might eventually be preferable.
- `inlay_hints_resolve` can miss hints that require a parent outside `resolve_range`; the file documents this limitation with a FIXME.
- Hashing for `InlayHint` intentionally hashes only lazy/computed discriminants for text edits rather than full edit contents. This supports stable resolution identity but means identity is approximate by design.
- Lazy properties must not resolve to empty text edits or empty tooltips. The code guards this with `never!`, but incorrect producers can still create poor client behavior.
- Context management for lifetime stacks and extern blocks depends on balanced syntax enter/leave events. Any dispatch that needs ancestor context must respect this traversal model.
- The iterator special case in `hint_iterator` depends on `core::iter::Iterator`, public visibility, module path membership, trait impl checks, and associated type normalization. Changes in famous-def lookup or type normalization can alter displayed labels.
- Range limiting first skips non-intersecting subtrees and later filters by full contained ranges. Producers that attach hints outside the entered node's range may be sensitive to that two-stage behavior.

## Test/Build Signals

- The embedded test module defines `DISABLED_CONFIG` and `TEST_CONFIG`, plus helpers `check`, `check_with_config`, `check_expect`, `check_edit`, and `check_no_edit`.
- `check_with_config` compares actual hint ranges and label text against annotations extracted from fixtures.
- `check_expect` snapshots structured `(range, label)` data with `expect_test`.
- `check_edit` applies all computed text edits from hints and snapshots the resulting source.
- `check_no_edit` asserts that a configuration produces no computed edits.
- Included regression tests cover disabled hints, malformed proc-macro expansions, closure dependency cycles, lifetime/parameter inference, and iterator associated-item display.
- A practical targeted build signal would be running the rust-analyzer `ide` crate tests for `inlay_hints`; this research pass did not execute the test suite.
