# Research: sources/mold/test/static-pie.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/static-pie.sh`
Purpose: checks static PIE links and runs, with and without relaxation. Important symbols/config: `-fPIE` hello-world object, executables `exe1` and `exe2` under `--no-relax`. Dependencies/integration: static PIE plus relaxation toggle. Risks/study notes: useful hardening/freestanding combination coverage.
