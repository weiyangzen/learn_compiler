# Research: sources/mold/test/symbol-version4.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version4.sh`
Purpose: runtime check for versioned symbols across two DSOs. Important symbols/config: `c.so` provides `foo` plus extra versions, `f.so` provides `bar` plus versioned aliases and calls `foo`; executable calling plain `foo` and `bar` prints `foo bar`. Dependencies/integration: multi-DSO versioned symbol resolution. Risks/study notes: shows default versions interoperate across library boundaries.
