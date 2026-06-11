# Research: sources/mold/test/version-script2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script2.sh`
Purpose: tests multiple version nodes assigning symbols `foo`, `bar`, `baz` in one DSO and propagating those versions into an executable’s dynamic references. Important symbols/config: nodes `ver1`, `ver2`, `ver3`; consumer calls all three and final exe dynsym should record `foo@ver1`, `bar@ver2`, `baz@ver3`. Dependencies/integration: versioned undefined references in executables. Risks/study notes: strong end-to-end version propagation example.
