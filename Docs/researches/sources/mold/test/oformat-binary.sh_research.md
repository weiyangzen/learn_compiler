# Research: sources/mold/test/oformat-binary.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/oformat-binary.sh`
Purpose: tests `--oformat=binary` map generation and omission of ELF-only sections. Important symbols/config: `_start` object linked at `0x4000` with `-Map`; map must show `.text` at `0x4000` and omit `.strtab`, `.shstrtab`, `.symtab`, `.comment`. Dependencies/integration: raw-binary output mode. Risks/study notes: good ABI/tooling relevance for firmware-style outputs.
