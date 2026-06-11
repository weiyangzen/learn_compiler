# Research: sources/lttng-tools/src/bin/lttng/commands/enable_events.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/enable_events.cpp`
- Purpose: implements `lttng enable-event`, supporting kernel/UST/agent domains, multiple instrumentation types, filters, loglevels, exclusions, and userspace probes.
- Important symbols/configuration: `event_rule_patterns` vector for comma-split patterns; many global option flags; parsers/helpers for probes, exclusions, and MI exclusion output; main worker `enable_events(const std::string&, const event_rule_patterns&)`.
- Dependencies: old event API (`lttng_event_create`, `lttng_enable_event_with_exclusions`), userspace probe parser, loglevel conversion helpers for each domain, dynamic pointer arrays for exclusions, MI event serialization, and sessiond communication helpers.
- Integration role: primary CLI-to-lib bridge for enabling tracepoint/probe/syscall/logger event rules on channels. It sets up `lttng_event` objects per pattern, validates domain/type/filter/exclusion compatibility, then calls ctl APIs and reports per-pattern success.
- Risks: very large multi-domain switch logic is hard to evolve consistently; mix of old `lttng_event` API with newer C++ RAII patterns; some return handling uses raw lib error codes directly as command return codes (`error_holder`), so semantics differ from pure `CMD_*`; exclusion validation depends on glob-shape heuristics and silently warns for some mismatches.
- Study notes: this is the best reference in the subset for legacy event enabling semantics. Compare it with `add_trigger.cpp`: both parse probes, filters, and loglevels, but one targets session event enabling while the other targets trigger event-rule conditions.
