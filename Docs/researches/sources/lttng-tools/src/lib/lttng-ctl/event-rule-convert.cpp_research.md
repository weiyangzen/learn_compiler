# Research: sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/event-rule-convert.cpp`
- Purpose: converts legacy `lttng_event` descriptions into newer `lttng_event_rule` objects across kernel, UST, and agent/logging domains.
- Key symbols: `create_log_level_rule_from_lttng_event()` maps legacy loglevel modes; `create_user_or_agent_event_rule_from_lttng_event<...>()` is a template for domains with name/loglevel/filter setters; `create_kernel_event_rule_from_lttng_event()` handles tracepoints, kprobes/function probes, syscalls, and uprobes; public `lttng::ctl::create_event_rule_from_lttng_event()` dispatches by domain and applies UST exclusions.
- Dependencies/integration: uses many event-rule factory/setter APIs, kernel probe location helpers, `lttng_event_get_userspace_probe_location()`, `fmt`, and exception-based error reporting (`LTTNG_THROW_*`).
- Risks/study notes: kernel `LTTNG_EVENT_ALL` is deliberately unsupported here and must be expanded by callers; exclusions are rejected outside UST; kprobe/function conversion changes semantics by setting instrumentation site explicitly.
