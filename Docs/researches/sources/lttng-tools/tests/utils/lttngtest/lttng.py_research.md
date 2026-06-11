# Research: sources/lttng-tools/tests/utils/lttngtest/lttng.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/lttngtest/lttng.py`
Purpose: concrete `lttngctl.Controller` implementation backed by the `lttng` CLI plus MI XML parsing.

Important symbols/configuration: mapping helpers convert abstract domains, contexts, and log levels to CLI/MI names; `_Channel` wraps channel-level commands like `enable-event`, `disable-event`, and context addition; `_ProcessAttributeTracker` models tracker state by querying MI XML and interpreting missing/present elements as policy states; `_Session` wraps session lifecycle, channel creation, rotation, snapshot, regeneration, agent-domain recording rules, and MI-based introspection; `LTTngClient` executes the CLI with `LTTNG_HOME`/`LTTNG_RUNDIR` from `environment._Environment`, defaults `LTTNG_SESSION_CONFIG_XSD_PATH`, and parses MI namespace `{https://lttng.org/xml/ns/lttng-mi}`.

Dependencies/integration: depends on abstract types from `lttngctl.py`, on `environment.py` for paths/env, and on the repo-built client binary. XML parsing is central to listing sessions, channels, rules, and tracker state.

Risks: command construction mixes safe `shlex.quote` paths with hand-built strings in some places; MI parsing assumes exact schema/tag names and often raises `InvalidMI` on missing elements; `_Session.add_context()` is a stub; `list_session_raw()` raises using `session_mi.tag` on an error path where `session_mi` is undefined; probe/function event parsing maps `event_name` and `symbol_name` to the same MI `name`, which may hide distinctions if MI ever encodes them separately.

Study notes: this file is the boundary between abstract test intent and concrete CLI semantics. Pay attention to agent domains vs explicit-channel domains; that split drives much of the API design.
