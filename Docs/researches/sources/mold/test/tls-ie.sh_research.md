# Research: sources/mold/test/tls-ie.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-ie.sh`
Purpose: tests `initial-exec` TLS inside a DSO used by an executable, with and without relaxation. Important symbols/config: DSO has IE `foo`/`bar`, executable has TLS `baz`; runtime prints `0 0 3 5 7`. Dependencies/integration: IE TLS model correctness across modules. Risks/study notes: demonstrates independent TLS storage for DSO/exe variables.
