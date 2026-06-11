# Research: sources/lttng-tools/src/common/tracepoints.hpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/tracepoints.hpp`
- Purpose: public declaration of the tracepoint-provider loading API and its custom deleter contract.
- Important symbols: `lttng::tracepoints::details::tracepoints_unload(void *)`; `tracepoints_load(const char *basename)` returning `std::unique_ptr<void, ...>`.
- Dependencies: `common/make-unique-wrapper.hpp` for the deleter type machinery.
- Integration role: header-only contract used by code that needs late-bound tracepoint provider libraries.
- Risks: raw `void *` handle keeps the API generic but type-unsafe; consumers must understand that success/failure is encoded as null/non-null unique pointer payload.
- Study notes: the deleter type is part of the function signature, so ABI changes here would ripple widely.
