# Research: sources/lttng-tools/src/lib/tpp/lttng-tpp-client.pc.in

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/lttng-tpp-client.pc.in`
- Purpose: pkg-config template for the client tracepoint provider library.
- Key symbols/config: `libdir=@lttnglibdir@`; `Libs: -L${libdir} -llttng-ust -llttng-ust-common`; include path only.
- Dependencies/integration: install metadata for downstream code using the client provider.
- Risks/study notes: it advertises UST libraries but not the provider library itself, implying usage may be header/probe oriented rather than normal link-by-name from this file alone.
