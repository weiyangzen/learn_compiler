# Research: sources/lttng-tools/src/bin/lttng-sessiond/save.cpp

Source group: `group-007321-5d5c2020db5b`
Grouped report: `Docs/researches/groups/group-007321-5d5c2020db5b_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/save.cpp`

Purpose: XML serialization of session state using the newer domain/channel/context/event-rule configuration model.

Important symbols/configuration:
- `session_config::writer`: RAII wrapper over `config_writer_*`; throws `save_error`/invalid-argument errors on failure.
- Large set of conversion helpers from modern enums/types to legacy XML schema strings:
  - buffer full/consumption/allocation/preallocation policies,
  - domain types,
  - context types,
  - blocking timeout encoding.
- Channel serialization:
  - `save_channel_attributes_from_config()`
  - `save_context_from_config()`
  - `save_events_from_config()`
  - `save_channel_from_config()`
- Event-rule serializers for:
  - user tracepoints,
  - JUL/Log4j/Log4j2/Python agent logging,
  - kernel tracepoints/syscalls/kprobes/uprobes.
- Process attribute tracker serialization:
  - `save_process_id_tracker_from_domain()`
  - `save_resolved_id_tracker_from_domain()`
- Domain serialization distinguishes regular domains from agent domains, with agent channel attributes sourced from the underlying UST default channel.
- `save_session()`:
  - checks access,
  - resolves output path,
  - creates directories/file via `run_as_*`,
  - writes `<sessions><session>...`,
  - saves domains, started state, attributes, outputs, rotation schedules.
- `cmd_save_sessions()` locks the session list and saves either one session or all accessible sessions.

Dependencies:
- New config classes (`domain`, `recording_channel_configuration`, trackers, contexts, agent domains).
- Legacy XML writer/schema constants from `common/config/session-config.hpp`.
- Many liblttng event-rule accessors.
- Session lock/ref helpers from `session.hpp`.

Integration role:
- Compatibility bridge: runtime state in modern C++ config objects is serialized into the legacy `.lttng` XML schema.

Risks:
- `event_rules` is an `unordered_map`, so serialized event order is not stable.
- Kernel-only / UST-only fields are sometimes written unconditionally because the schema tolerates them; readers must preserve that compatibility.
- Agent domains depend on finding default internal UST channels by special names; absent channels yield empty `<channels>` sections.

Study notes:
- This file is mostly translation logic, not business logic.
- Good place to study how modern configuration objects map back to persisted schema.
