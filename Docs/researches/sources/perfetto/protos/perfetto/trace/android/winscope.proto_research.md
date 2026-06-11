# Research: sources/perfetto/protos/perfetto/trace/android/winscope.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/winscope.proto`
Purpose: descriptor-root umbrella for Winscope top-level payloads. Key symbols: `WinscopeTraceData` with optional fields for layers snapshots, transactions, shell transitions, protolog, extensions, view capture, and Android input. Dependencies: imports multiple Winscope-relevant protos including `winscope_extensions_impl.proto`. Integration role: generates a consolidated descriptor for tooling rather than defining a runtime container format alone. Risks/study: comments make clear this is descriptor-generation-oriented; field numbers become top-level extension points for tooling.
