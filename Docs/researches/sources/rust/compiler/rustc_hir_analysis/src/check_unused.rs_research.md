# Research: sources/rust/compiler/rustc_hir_analysis/src/check_unused.rs

## Purpose

`check_unused.rs` implements the `check_unused_traits` query, which emits `unused_imports` lints for private trait imports that were recorded as maybe unused during resolution and never used by method lookup or type checking.

## Important APIs/Data Structures

- `UnusedImport` is a small diagnostic wrapper carrying `TyCtxt` and the import `Span`; it formats either `unused import: \`snippet\`` or a fallback message.
- `check_unused_traits(tcx, ())` is the only query entry point in the file.
- `UnordSet<LocalDefId>` stores trait import `LocalDefId`s collected from body owners via `tcx.used_trait_imports`.
- `tcx.resolutions(()).maybe_unused_trait_imports` supplies candidate `use` items from name resolution.

## Control Flow

The query first iterates all HIR body owners and unions every recorded `used_trait_imports` item into an unordered set. It then visits each resolution candidate marked as a maybe-unused trait import, skips public imports, skips imports that were used, skips dummy spans, extracts the `use` path from the HIR item, and emits the builtin `UNUSED_IMPORTS` lint on the path span.

## Dependencies

The file depends on rustc unordered data structures, diagnostic construction, HIR definition kinds and item lookup, `TyCtxt`, builtin lint definitions, spans, and tracing. It deliberately uses `hir_body_owners` rather than `hir_par_body_owners` because anonymous constants can create type-checking query cycles.

## Integration Points

`lib.rs` registers this query as `check_unused_traits`, and late analysis calls it after type checking has populated `used_trait_imports` for body owners. The lint integrates with the normal rustc lint emission path through `tcx.emit_node_span_lint`.

## Risks

The main risk is query timing: running before all body owners have recorded trait import usage would produce false unused warnings. Public imports are intentionally skipped because they may be part of an exported API surface. Dummy spans and missing snippets must remain non-fatal to avoid noisy diagnostics from generated code or recovered HIR.

## Test/Build Signals

Build signals are successful registration of `check_unused_traits` and compatibility with `used_trait_imports` and resolution data shapes. Test signals should include private unused trait imports, trait imports used only for method resolution, public reexports, generated or dummy-span imports, multiple body owners, and anonymous-constant cases that must not introduce query cycles.
