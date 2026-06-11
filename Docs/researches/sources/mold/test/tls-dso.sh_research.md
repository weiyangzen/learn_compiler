# Research: sources/mold/test/tls-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-dso.sh`
Purpose: runtime test for TLS variables shared between a DSO and executable. Important symbols/config: DSO defines `_Thread_local bar` and imports `foo`; executable defines `foo`, imports `bar`, and all getters must see `5 3 5 3 5 3`. Dependencies/integration: cross-module TLS resolution. Risks/study notes: straightforward shared TLS ABI coverage.
