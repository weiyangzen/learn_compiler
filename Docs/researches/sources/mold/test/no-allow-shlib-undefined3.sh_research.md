# Research: sources/mold/test/no-allow-shlib-undefined3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/no-allow-shlib-undefined3.sh`
Purpose: tests `--no-allow-shlib-undefined` in a transitive DSO graph and with/without explicit provider presence on the link line. Important symbols/config: `libbaz -> libbar -> libfoo`; after replacing `libfoo` with empty DSO, linking only `-lbar -lbaz` succeeds but adding `-lfoo` should expose undefined `foo`. Dependencies/integration: explicit vs transitive dependency validation distinction. Risks/study notes: nuanced policy test.
