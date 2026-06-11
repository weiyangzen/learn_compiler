# Research: sources/perfetto/src/trace_processor/importers/etm/BUILD.gn

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/BUILD.gn`
Purpose: build definition for the ETM importer. It gates on `enable_perfetto_etm_importer`, splits public headers into `etm_header`, implementation into `etm`, and a focused unit-test source set.
Dependencies: OpenCSD (`../../../../gn:open_csd`), common/perf importers, storage/tables/types, and build-id utilities. Study note: ABI/tooling relevance is high because OpenCSD linkage and `tables_python` deps define generated-table availability for this importer.
