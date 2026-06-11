# Research: sources/mold/test/lto-mixed-gcc-slim-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-mixed-gcc-slim-archive.sh`
Purpose: regression that unreferenced GCC slim LTO archive members do not abort a Clang LTO link. Important symbols/config: Clang `main` doesn’t use archive `foo`, final executable runs. Dependencies/integration: archive scanning must ignore incompatible unclaimed LTO members. Risks/study notes: subtle mixed-plugin robustness case.
