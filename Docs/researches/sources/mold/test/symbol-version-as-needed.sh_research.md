# Research: sources/mold/test/symbol-version-as-needed.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version-as-needed.sh`
Purpose: checks `--as-needed` works correctly with versioned symbol references. Important symbols/config: `libfoo.so` exports `foo@ver1` and `foo@@ver2`, object references `foo@ver2`; executable should keep needed DSO and print `foo2`. Dependencies/integration: versioned symbol selection influences as-needed retention. Risks/study notes: uses `.symver` on both producer and consumer sides.
