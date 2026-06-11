# Research: sources/mold/test/no-allow-shlib-undefined-circular.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined-circular.sh`
Purpose: checks `--no-allow-shlib-undefined` diagnoses unresolved circular shared-library dependencies. Important symbols/config: `libfoo.so` ends up needing `baz` from nowhere after a circular `foo`/`bar` setup; final link must report `libfoo.so: ... undefined symbol: baz`. Dependencies/integration: DSO undefined-reference validation across dependency graph. Risks/study notes: skipped on FreeBSD.
