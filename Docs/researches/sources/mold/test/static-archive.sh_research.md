# Research: sources/mold/test/static-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/static-archive.sh`
Purpose: tests tracing and extraction from a normal static archive, including long member names. Important symbols/config: archive `d.a` contains `long-long-long-filename.o` and `b.o`; `--trace` output must mention each member, runtime prints `8`. Dependencies/integration: archive table handling and trace output. Risks/study notes: long filenames matter because archive formats have special encodings.
