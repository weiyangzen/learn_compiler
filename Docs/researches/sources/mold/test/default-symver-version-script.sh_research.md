# Research: sources/mold/test/default-symver-version-script.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/default-symver-version-script.sh`
Purpose: tests `--default-symver` together with a version script. Important symbols/config: single exported `foo`, version script `{ global: foo; local: *; };`, expected dynsym name `foo@@c.so`. Dependencies/integration: uses `readelf --dyn-syms`; ensures default version naming picks output file name when explicit script scopes visibility. Risks/study notes: symbolic expectation is string-based and tied to output filename.
