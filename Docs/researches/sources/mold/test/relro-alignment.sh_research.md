# Research: sources/mold/test/relro-alignment.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relro-alignment.sh`
Purpose: validates `PT_GNU_RELRO` ends on a page boundary under relro layouts. Important symbols/config: runtime code introspects program headers via `__ehdr_start` and prints `Aligned`; tested for plain `-z relro` and with `-z separate-loadable-segments`. Dependencies/integration: combines runtime ELF parsing with layout policy. Risks/study notes: very ABI-focused and architecture-gated.
