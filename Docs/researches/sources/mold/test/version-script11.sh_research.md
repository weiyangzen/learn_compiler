# Research: sources/mold/test/version-script11.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script11.sh`
Purpose: checks local patterns can hide names even when `global: *` is present. Important symbols/config: script `VER_X1 { global: *; local: b*; };`; `foo` exported/versioned, `bar` and `baz` hidden. Dependencies/integration: precedence of local over broad global. Risks/study notes: small but semantic-rich.
