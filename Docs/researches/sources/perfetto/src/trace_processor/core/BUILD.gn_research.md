# Research: sources/perfetto/src/trace_processor/core/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/BUILD.gn`
- Small grouping BUILD file for new trace-processor “core” subpackages.
- Important configuration: `group("core")` depending on `common`, `dataframe`, and `interpreter`.
- Integration role: coarse aggregation target for low-level core abstractions.
- Risks/study notes: no sources here; structure indicates an intentional subsystem split rather than code.
