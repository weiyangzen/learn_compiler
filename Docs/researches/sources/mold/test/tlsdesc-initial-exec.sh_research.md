# Research: sources/mold/test/tlsdesc-initial-exec.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc-initial-exec.sh`
Purpose: checks TLSDESC relocations can relax away to non-TLSDESC forms when initial-exec assumptions hold, and remain when `--no-relax` is used. Important symbols/config: DSO defines TLS `foo=5`, executable and helper read it; both variants print `5 5 5`, but objdump dynamic relocs should omit vs include `TLS_DESC`. Dependencies/integration: TLSDESC relaxation observability. Risks/study notes: very binary-tooling relevant.
