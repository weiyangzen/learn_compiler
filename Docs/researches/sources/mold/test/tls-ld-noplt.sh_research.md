# Research: sources/mold/test/tls-ld-noplt.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-ld-noplt.sh`
Purpose: tests local-dynamic TLS from `-fno-plt` code, with and without relaxation. Important symbols/config: external TLS `foo`, static TLS `bar`, helper address getters; runtime prints `3 5 3 5`. Dependencies/integration: LD TLS model plus no-PLT sequences. Risks/study notes: complements optimized/non-optimized `tls-ld.sh`.
