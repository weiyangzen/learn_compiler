# Research: sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/BUILD.gn

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/BUILD.gn`
Purpose: GN build definition for the `syntaqlite` Perfetto SQL parser/tokenizer subset and an optional standalone dialect shared library. Important symbols/configuration: `_syntaqlite_sources` names the amalgamated generated parser; `source_set("syntaqlite")` adds `inline_dispatch.h` and `utils.h`, defines `SYNTAQLITE_INLINE_DIALECT_DISPATCH="src/trace_processor/perfetto_sql/syntaqlite/inline_dispatch.h"` to inline dialect dispatch, and scopes visibility to parser/tokenizer/doc consumers; `shared_library("perfetto_fmt_dialect")` is gated by `perfetto_build_standalone` and sets `SYNTAQLITE_SHARED`, with macOS dynamic lookup flags. Dependencies/integration: requires `enable_perfetto_trace_processor_sqlite` and links default Perfetto deps; comments tie the generated sources back to `perfetto.y`, `perfetto.synq`, and `tools/gen_syntaqlite_parser`. Risks/study notes: the inline-dispatch define is performance-sensitive build plumbing; the shared dialect library is explicitly not a runtime Perfetto dependency, only a formatter/plugin artifact.
