# Research: sources/mold/third-party/tbb/src/tbb/def/mac64-tbb.def

Source group: `group-007406-4a70ca9b1164`
Grouped report: `Docs/researches/groups/group-007406-4a70ca9b1164_research.md`

## `sources/mold/third-party/tbb/src/tbb/def/mac64-tbb.def`
- Purpose: macOS export list for the TBB dynamic library.
- Important contents: exported symbols mirror Linux 64-bit coverage, but are listed with leading double underscores as Mach-O symbol spellings.
- Configuration note: file comments explicitly warn that the underscore policy is subtle and should ideally be normalized via `__TBB_SYMBOL`.
- Integration role: drives symbol export control on macOS builds, including version symbols `_TBB_runtime_interface_version` and `_TBB_runtime_version`.
- Risks: the comment indicates known ambiguity around underscore handling; wrong spelling here would cause loader-visible symbol mismatches.
