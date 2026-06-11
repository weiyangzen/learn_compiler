# Research: sources/lttng-tools/src/lib/tpp/common.hpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/common.hpp`
- Purpose: shared/common tracepoint provider header.
- Key symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER lttng_common`, self-include macro, tracepoint headers.
- Dependencies/integration: intended reusable provider for tracepoints shared across binaries/libraries.
- Risks/study notes: no event declarations yet, so ABI surface is effectively just the provider namespace.
