# Research: sources/lttng-tools/src/bin/lttng-sessiond/cmd.cpp

Source group: `group-007317-f71ce9b8f87d`
Grouped report: `Docs/researches/groups/group-007317-f71ce9b8f87d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/cmd.cpp`
Purpose: central `lttng-sessiond` command implementation file for client-thread operations. It handles session creation/destruction, channel/event/context management, consumer URI and relayd setup, start/stop, listing, snapshots, rotation, triggers/error queries, process-attribute tracking, metadata/statedump regeneration, and async channel-memory reclamation.

Important symbols/configuration: `cmd_*` entry points are the public command handlers; `cmd_enable_channel_internal()` and `_cmd_enable_event()` are the main internal workflow hubs. `destroy_completion_handler` plus `wait_on_path()` defer destroy completion for explicit `shm_path` sessions. `relayd_net_seq_idx` assigns per-relayd stream matching ids. The file hard-codes important policy/default behavior such as reserved metadata channel rejection, agent default channel names, `SESSION_DESTROY_SHM_PATH_CHECK_DELAY_US`, CTF2 requiring relayd minor `>= 15`, live-session timer overrides, and strict power-of-two subbuffer validation.

Dependencies: heavily coupled to session/config/orchestrator types (`session.hpp`, `domain.hpp`, `ust-domain-orchestrator.hpp`, kernel orchestrator accessors), consumer/relayd plumbing, notification and rotation threads, public `lttng_*` ABI structs/serializers, URCU read locks, and many helper APIs for trace chunks, filters, event rules, triggers, and snapshot outputs.

Integration role: this is effectively the translation layer between wire/protocol commands and the internal configuration/runtime model. A repeated pattern is “config-first, then tracer/orchestrator call, with rollback on failure”, especially for channel creation, process tracking policy changes, inclusion set updates, and event-rule enablement. It also serializes command replies directly into `lttng_payload`/`lttcomm_lttng_msg` formats, so it sits on an ABI boundary.

Risks: very large multi-responsibility file with mixed exception-based and integer error-code control flow, making recovery paths hard to audit. Several invalid-enum/default cases call `abort()`, so corrupted or unchecked inputs in internal paths are fatal. Agent domains have special-case limitations (single default-named channel, internal UST funnel events). Some paths are explicitly not fully rollback-safe, e.g. app contexts added to agents. Async destroy/reclaim logic depends on deferred callbacks, socket ownership transfer, and timer/thread cooperation, which raises lifetime/race complexity.

Study notes: follow the orchestration boundaries first: `cmd_enable_channel_internal()`, `_cmd_enable_event()`, `cmd_start_trace()`, `cmd_rotate_session()`, and `cmd_reclaim_channel_memory()`. The process-attribute tracker helpers at the top show how legacy public enums are mapped into the newer config/orchestrator model. The listing helpers (`serialize_event_rule_config_to_payload()`, `list_events_from_domain()`) also show the “new config model -> legacy reply ABI” bridge.
