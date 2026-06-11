# Research: sources/mold/test/non-canonical-plt.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/non-canonical-plt.sh`
Purpose: checks function-address equality when DSOs return their own function pointers and another object returns an imported pointer. Important symbols/config: `foo`, `bar`, `baz` return addresses; runtime expects `1 1 1`, dynsym entries for `foo`/`bar` should have zero value. Dependencies/integration: PLT canonicalization/non-canonical entry avoidance. Risks/study notes: subtle dynamic linking ABI behavior.
