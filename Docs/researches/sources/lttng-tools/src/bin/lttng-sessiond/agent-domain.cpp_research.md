# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.cpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-domain.cpp`
- Purpose: provides minimal lookup helpers for `config::agent_domain`.
- Important symbols: `get_event_rule_configuration()` throws if a referenced `lttng_event_rule` is not present; `has_event_rule_configuration()` is a non-throwing existence check.
- Dependencies: `agent-domain.hpp` and `recording-channel-configuration.hpp` include chain.
- Integration role: this is the small implementation layer behind the in-header agent-domain container abstraction.
- Risks and study notes: lookup is by `std::reference_wrapper<const lttng_event_rule>`, so correctness depends on referenced event-rule object identity/lifetime, not structural copies.
