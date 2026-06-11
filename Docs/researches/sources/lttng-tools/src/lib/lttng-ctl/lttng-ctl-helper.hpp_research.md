# Research: sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-helper.hpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/lttng-ctl-helper.hpp`
- Purpose: small internal control-library header for sessiond request helpers and shared utility declarations.
- Key symbols: `lttng_ctl_copy_lttng_domain()`, `lttng_ctl_ask_sessiond_fds_varlen()`, `lttng_ctl_ask_sessiond_payload()`, inline convenience wrappers, `lttng_check_in_tracing_group()`, `connect_sessiond()`.
- Dependencies/integration: foundational header for most `lttng-ctl` translation units; couples library code to `sessiond-comm` message/payload types.
- Risks/study notes: helper API exposes two reply styles: raw payload/cmd-header buffers and structured `lttng_payload`; understanding which callers expect fds matters for ABI/protocol work.
