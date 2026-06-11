# Research: sources/perfetto/include/perfetto/public/abi/BUILD.gn

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/BUILD.gn`
- Purpose: GN split for ABI-stable public C headers.
- Key symbols/config: `source_set("base")` for `atomic.h`/`export.h`; `source_set("public")` for producer, tracing, stream-writer, decoder, and track-event ABI headers.
- Dependencies/integration: keeps ABI headers factored from convenience wrappers in `include/perfetto/public`.
- Risks/study notes: build graph implies ABI base is intentionally minimal to support C consumers and shared-library boundaries.
