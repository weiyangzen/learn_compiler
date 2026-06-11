# Research: sources/lttng-tools/src/lib/tpp/client.hpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/client.hpp`
- Purpose: tracepoint provider header for client-side TPP probes.
- Key symbols/config: sets `LTTNG_UST_TRACEPOINT_PROVIDER lttng_client`; sets self-include path; includes `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>`.
- Dependencies/integration: consumed by `client.cpp`; intended site for future `LTTNG_UST_TRACEPOINT_EVENT*` macros.
- Risks/study notes: file is deliberately empty of events; provider/include macro correctness matters for generated symbol names and multiple-read behavior.
