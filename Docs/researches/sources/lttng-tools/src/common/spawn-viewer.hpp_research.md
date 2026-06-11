# Research: sources/lttng-tools/src/common/spawn-viewer.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/spawn-viewer.hpp`
Exports `spawn_viewer()` as `extern "C"` with `LTTNG_EXPORT`, with an explicit note that the symbol was accidentally made public before 2.12 and cannot be removed. Integration role is ABI preservation more than API design; study note: header documents the non-returning-on-success behavior.
