# Research: sources/mold/test/spare-program-headers.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/spare-program-headers.sh`
Purpose: tests `--spare-program-headers=N` reserves extra `NULL` program headers. Important symbols/config: executables built with `0`, `1`, and `5` spare headers; `readelf -Wl` counts `NULL` entries. Dependencies/integration: ELF header capacity planning feature. Risks/study notes: useful for post-link binary patchers.
