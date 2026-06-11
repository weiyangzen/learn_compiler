# Research: sources/mold/test/tlsdesc.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc.sh`
Purpose: broad TLSDESC regression covering executable-only and shared-library cases, with and without relaxation. Important symbols/config: external TLS `foo`, DSO/exe TLS `bar`/`baz`; all variants print `42 3 5`. Dependencies/integration: core TLSDESC functionality matrix. Risks/study notes: central reference for TLSDESC behavior.
