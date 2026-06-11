# Research: sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.hpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.hpp`
- Purpose: declaration surface for legacy-event to event-rule conversion.
- Key symbols: `lttng::ctl::create_event_rule_from_lttng_event(...)`.
- Dependencies/integration: includes internal event-rule smart-pointer type (`event_rule_uptr`), `c_string_view`, `vendor/optional.hpp`, and public `lttng.h`; consumed by `lttng-ctl.cpp`.
- Risks/study notes: header exposes C++-only API in the control library internals; callers must handle exceptions thrown by the implementation.
