# Research: sources/mold/test/tlsdesc-local-dynamic.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tlsdesc-local-dynamic.sh`
Purpose: tests TLSDESC with local-dynamic TLS model. Important symbols/config: external TLS `foo`, static TLS `bar=5`; executable sets `foo=42` and expects `42 5` with and without `--no-relax`. Dependencies/integration: TLSDESC plus local-dynamic lowering. Risks/study notes: mirrors non-TLSDESC local-dynamic coverage.
