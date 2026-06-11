# Research: sources/mold/test/section-align.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/section-align.sh`
Purpose: verifies `--section-align` sets output section alignment and rejects non-power-of-two values. Important symbols/config: `.foo` section alignment set to `0x2000` then `256`; `3` must error. Dependencies/integration: explicit output-section alignment control. Risks/study notes: metadata/validation feature with ABI implications.
