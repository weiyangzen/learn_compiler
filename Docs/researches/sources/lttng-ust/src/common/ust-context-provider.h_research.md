# Research: sources/lttng-ust/src/common/ust-context-provider.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/ust-context-provider.h`
- Purpose: defines the ABI for pluggable context providers and app context callback data.
- Important symbols: `struct lttng_ust_ctx_value`, `struct lttng_ust_context_provider`, `struct lttng_ust_app_context`, and register/unregister functions.
- Dependencies/configuration: uses public event types plus internal dynamic-type enum.
- Integration role: lets probes or integrations provide custom context fields whose size/record/value functions plug into UST event recording.
- Risks: explicitly ABI-sensitive; structures must only grow by appending fields and consumers must inspect `struct_size` before using newer tail fields.
- Study notes: the comments are strong ABI guidance; this file matters for JNI/external integrations even though it lives under `common/`.
