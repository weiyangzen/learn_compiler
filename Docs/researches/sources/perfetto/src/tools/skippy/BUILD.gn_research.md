# Research: sources/perfetto/src/tools/skippy/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/skippy/BUILD.gn`
- Minimal GN target for `skippy`, a test/debug executable.
- Important configuration: plain `executable("skippy")`, `testonly = true`, deps only on default deps and `base`.
- Integration role: makes the CPU-affinity stepping tool available in Perfetto test builds.
- Risks/study notes: intentionally tiny; no platform guards here despite Linux-specific implementation.
