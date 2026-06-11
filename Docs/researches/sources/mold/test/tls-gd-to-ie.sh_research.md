# Research: sources/mold/test/tls-gd-to-ie.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-gd-to-ie.sh`
Purpose: checks GD-to-IE TLS relaxation in DSOs and under `-z nodlopen`, with and without `--no-relax`. Important symbols/config: shared object with GD model locals/globals `x1/x2/x3`, executable calls `foo()` and expects `1 2 3` in four build variants. Dependencies/integration: TLS model relaxation policy. Risks/study notes: `-z nodlopen` can enable stronger assumptions.
