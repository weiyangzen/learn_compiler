# Research: sources/mold/test/version-script12.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script12.sh`
Purpose: tests precedence between `global: *`, explicit global wildcard, and later `local` patterns. Important symbols/config: globals `xyz` and `*foo_*`, locals `*foo*`; resulting dynsym keeps `xyz` and `foo_bar`, hides plain `foo`-like matches such as `foo123`. Dependencies/integration: pattern-precedence edge case. Risks/study notes: comments are absent, so output expectations define semantics.
