# Research: sources/mold/test/tls-common.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-common.sh`
Purpose: checks assembler `.tls_common` symbols link and run. Important symbols/config: `.tls_common foo,4,4`, C11 consumer prints `foo=0`, and output must contain `.tls_common` section. Dependencies/integration: TLS common symbol materialization. Risks/study notes: gated by assembler support.
