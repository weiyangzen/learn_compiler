# Research: sources/mold/test/sysroot-linker-script.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/sysroot-linker-script.sh`
Purpose: checks `--sysroot` rewrites absolute paths inside linker scripts. Important symbols/config: script `INPUT(/foo/bar/libfoo.a)` under sysroot `$t/`; consumer calls `foo()`. Dependencies/integration: sysroot expansion within script contents, not just command-line `-L`. Risks/study notes: architecture skips reflect toolchain path quirks.
