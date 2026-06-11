# Research: sources/mold/test/dependency-file-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/dependency-file-lto.sh`
Purpose: verifies `-dependency-file` works for LTO links and omits temp paths. Important symbols/config: one `-flto` object; depfile must list `/exe:.../a.o`, separate `a.o:` target, and no `/tmp`. Dependencies/integration: regression for dependency output after plugin-driven links. Risks/study notes: path normalization/stability is the key concern.
