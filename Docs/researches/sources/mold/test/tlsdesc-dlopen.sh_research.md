# Research: sources/mold/test/tlsdesc-dlopen.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc-dlopen.sh`
Purpose: checks TLSDESC model works for dlopened DSOs with large TLS blocks. Important symbols/config: same large `foo[10000]` pattern as GD dlopen test, compiled with `$tlsdesc_opt`; `dlopen`/`dlsym` consumer expects `3 0 5`. Dependencies/integration: TLSDESC relocation/runtime loader path. Risks/study notes: gated by `supports_tlsdesc`.
