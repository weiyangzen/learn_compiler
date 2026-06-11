# Research: sources/lttng-tools/src/lib/tpp/lttng-tpp-consumerd.pc.in

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-consumerd.pc.in`
- Purpose: pkg-config template for consumerd tracepoints.
- Key symbols/config: points `libdir` at `@lttnglibdir@`, exports UST link flags.
- Dependencies/integration: install-time consumerd instrumentation metadata.
- Risks/study notes: metadata mirrors other providers; any divergence in real library naming/install location would break downstream discovery.
