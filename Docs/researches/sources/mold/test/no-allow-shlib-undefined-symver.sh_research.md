# Research: sources/mold/test/no-allow-shlib-undefined-symver.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined-symver.sh`
Purpose: checks versioned DSO undefined references are validated against matching non-default symbol versions. Important symbols/config: `libfoo.so` defines `foo@VER_1.0`, `libbar.so` references that via `.symver`, final link with both DSOs must succeed under `--no-allow-shlib-undefined`. Dependencies/integration: versioned symbol resolution in DSO validation. Risks/study notes: useful for understanding how versym/verneed participate in undefined checks.
