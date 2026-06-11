# Research: sources/mold/test/undefined-glob-gc-sections.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/undefined-glob-gc-sections.sh`
Purpose: tests `--undefined-glob='foo*'` roots archive members even under `--gc-sections`. Important symbols/config: archive has `foo`, `foobar`, `baz`; final symtab should keep `foo` and `foobar` only. Dependencies/integration: pattern-rooting plus section GC. Risks/study notes: complements non-GC glob test.
