# Research: sources/mold/third-party/zlib/Makefile

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/Makefile`
- Minimal stub makefile that refuses normal builds until `./configure` has produced a real makefile.
- Important symbols/config: `all` prints guidance, `distclean` delegates to `Makefile.in`.
- Dependencies/integration: this is the autoconf-style entrypoint guard for non-CMake builds.
- Risks/study notes: intentionally non-functional for compilation; only meaningful as a bootstrap convenience and cleanup shim.
