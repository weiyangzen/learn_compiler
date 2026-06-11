# Research: sources/mold/test/undefined-glob.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/undefined-glob.sh`
Purpose: checks `--undefined-glob` extracts archive members matching a pattern. Important symbols/config: without option none of `foo/foobar/baz` appear; with `foo*`, `foo` and `foobar` are included but `baz` is not. Dependencies/integration: glob-based undefined root set. Risks/study notes: static-link only via `test_cflags -static`.
