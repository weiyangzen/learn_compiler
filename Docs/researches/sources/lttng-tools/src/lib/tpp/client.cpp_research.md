# Research: sources/lttng-tools/src/lib/tpp/client.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/client.cpp`
- Purpose: probe-definition translation unit for the `lttng_client` tracepoint provider.
- Key symbols: defines `LTTNG_UST_TRACEPOINT_CREATE_PROBES` then includes `client.hpp`.
- Dependencies/integration: standard LTTng-UST pattern where one TU emits probe code from the provider header.
- Risks/study notes: with no `LTTNG_UST_TRACEPOINT_EVENT()` declarations in the header, this currently generates only provider scaffolding.
