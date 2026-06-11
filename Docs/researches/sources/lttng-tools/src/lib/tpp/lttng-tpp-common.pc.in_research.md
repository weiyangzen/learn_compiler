# Research: sources/lttng-tools/src/lib/tpp/lttng-tpp-common.pc.in

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-common.pc.in`
- Purpose: pkg-config template for the common tracepoint provider.
- Key symbols/config: same structure as other TPP `.pc` templates with `Name: LTTng Common tracepoints`.
- Dependencies/integration: packaging metadata only.
- Risks/study notes: same caveat as above on whether downstreams must add the actual provider library separately.
