# Research: sources/perfetto/src/perfetto_cmd/main.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/main.cc`
- Purpose: thin executable entrypoint.
- Important symbols: `main(int argc, char** argv)` delegates directly to `perfetto::PerfettoCmdMain`.
- Dependencies/integration: links against `perfetto/ext/traced/traced.h`, which exports the library entrypoint used by the standalone binary.
- Risks/study notes: all real behavior lives in library code, making this file ABI/trampoline-only.
