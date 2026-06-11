# Research: sources/mold/test/tls-gd-noplt.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-gd-noplt.sh`
Purpose: tests global-dynamic TLS access from `-fno-plt` code across executable and DSOs, with and without relaxation. Important symbols/config: TLS vars `x1`..`x6` spread across main and two DSOs; runtime prints `1 2 3 4 5 6`. Dependencies/integration: TLS GD model plus no-PLT call sequences and mixed relaxation. Risks/study notes: rich cross-feature interaction.
