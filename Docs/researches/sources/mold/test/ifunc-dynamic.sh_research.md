# Research: sources/mold/test/ifunc-dynamic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/ifunc-dynamic.sh`
Purpose: tests local static IFUNC resolution in dynamically linked executables under lazy and eager binding. Important symbols/config: static IFUNC `foobar` resolves to `real_foobar`; both `-z lazy` and `-z now` executables run. Dependencies/integration: local IFUNC relocation/binding timing coverage. Risks/study notes: guards against mode-specific resolver breakage.
