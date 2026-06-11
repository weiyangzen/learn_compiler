# Research: sources/mold/test/run-clang.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/run-clang.sh`
Purpose: verifies `mold-wrapper.so` can transparently redirect Clang when it thinks it is invoking `/usr/bin/ld`. Important symbols/config: `LD_PRELOAD` and `MOLD_PATH` point to mold/wrapper, Clang links with `-fuse-ld=/usr/bin/ld`, output `.comment` must mention mold. Dependencies/integration: wrapper integration with external compiler driver. Risks/study notes: skips ASAN because LD_PRELOAD clashes.
