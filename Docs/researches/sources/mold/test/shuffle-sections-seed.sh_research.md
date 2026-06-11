# Research: sources/mold/test/shuffle-sections-seed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/shuffle-sections-seed.sh`
Purpose: tests deterministic seeded `-shuffle-sections`. Important symbols/config: two large object files; output with seed `42` must differ from unshuffled but match another `42` build, while seed `5` differs again. Dependencies/integration: randomized layout feature with reproducibility controls. Risks/study notes: strong seed-determinism assertion.
