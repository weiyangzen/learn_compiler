# Research: sources/mold/test/defsym-missing-symbol.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/defsym-missing-symbol.sh`
Purpose: verifies missing RHS targets in `-defsym` produce a clear undefined-symbol diagnostic. Important symbols/config: trivial `main`; link uses `-defsym=foo=bar` and expects `undefined symbol: bar`. Dependencies/integration: shell `not` harness from `common.inc`. Risks/study notes: diagnostics are part of contract here.
