# Research: sources/lttng-tools/include/lttng/domain.h

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/domain.h`
Purpose: public definition of tracing domains and listing API for session domains. Important symbols: `lttng_domain_type`, `lttng_buffer_type`, `struct lttng_domain`, and `lttng_list_domains()`. Dependencies: exported constants and ABI sizing from `constant.h`. Integration role: foundational descriptor passed through handles, channel/event APIs, and session queries; union `attr` allows domain-specific metadata like `pid` or `exec_name`. Risks/study notes: comments require zero-initialization before use; enum numbering is partially fixed manually, so additions must preserve compatibility.
