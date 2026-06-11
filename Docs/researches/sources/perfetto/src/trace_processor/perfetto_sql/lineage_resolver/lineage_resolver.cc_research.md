# Research: sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.cc

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/lineage_resolver/lineage_resolver.cc`
- Purpose: discovers `.sql` modules, parses them in two passes, expands macros, indexes symbol definitions, and resolves cross-module references plus missing includes/errors.
- Important symbols/flow: `ModuleNameFromRelPath`; `RawRefs`, `ScratchSymbol`, `ScratchModule`; `MacroRegistry` plus `MacroLookupCb`; `CollectStatementRefs`; `PassA` collects module includes, top-level defined symbols, and macro bodies; `PassB` reparses with macro lookup to collect refs from expanded ASTs; `Materialise` and `MaterialiseModule` resolve refs into `uses`, `implicit_uses`, and `intrinsics_or_external`; `Resolver::Resolve` sorts/dedupes discovered modules and flags symbol collisions.
- Dependencies: file walking/reading, `syntaqlite` parser/token spans, shared intrinsic macro expander, Perfetto hash maps/string utils/logging.
- Integration role: converts source trees into `ResolvedModule` records, treating `prelude.*` as implicit and expanding both intrinsic and user macros so macro-body references are attributed to callers.
- Risks/study notes: discovery dedupes by module name with first-found-wins after sort, so duplicate modules across roots are silently shadowed except for symbol-level collisions; relation/function/macro resolution is by bare name only, so same-name definitions across modules are ambiguous and reported as errors but still resolved deterministically to first-defined; only table/view/function bodies collect refs, not delegating-function or macro bodies directly.
