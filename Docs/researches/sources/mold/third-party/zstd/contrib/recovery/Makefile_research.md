# Research: sources/mold/third-party/zstd/contrib/recovery/Makefile

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/recovery/Makefile`
- Purpose: build script for the `recover_directory` utility against `libzstd.a` and program helpers.
- Important symbols/deps: strong warning set, `ZSTDLIBDIR`/`PROGRAMDIR` overrides, target `recover_directory`, and clean rule.
- Risks/study notes: simple standalone tool build; no tests or install targets shown.
