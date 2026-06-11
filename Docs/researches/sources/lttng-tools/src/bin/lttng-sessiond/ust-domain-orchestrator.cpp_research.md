# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.cpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.cpp`
Purpose: central runtime orchestrator for a recording session’s UST domain. It owns per-session UST state, synchronizes traced apps with channel/event/context/tracking configuration, manages per-UID vs per-PID trace classes and stream groups, controls start/stop/rotate/clear/snapshot flows, and bridges high-level session commands to app and consumer actions.

Important symbols/configuration: `_make_ust_context_attr()` maps config context types to `lttng_ust_context_attr`; constructor stores consumer output and shared-memory roots; `_find_or_create_per_uid_trace_class()` / `_find_or_create_per_pid_trace_class()` populate trace-class maps and global `ust-trace-class-index`; `_find_or_create_app_session()` constructs per-app runtime state and output paths; `_create_channel_per_uid()` shares consumer buffers across same `(uid, abi)` apps, while `_create_channel_per_pid()` creates app-private buffers; `_synchronize_all_channels()` and `synchronize_app()` apply channel/event/context config; `start()`, `stop()`, `rotate()`, `clear()`, `open_packets()`, `record_snapshot()`, `regenerate_metadata()`, and `reclaim_channel_memory()` implement session operations across the owned consumer stream groups.

Dependencies/integration: depends on config-layer channel/event/context objects, `ust-app` lifecycle, `ust-consumer`, `ust-app-channel`, `ust-app-event`, `ust-app-session`, notification thread commands, the pending memory reclamation registry, and the global trace-class index. This file is the new higher-level replacement for scattered legacy UST helper flows.

Risks: complex state machine plus mixed ownership modes. Correctness depends on session lock protection for `_app_sessions` and map mutations, RCU-protected app iteration, consistent consumer-key/trace-class metadata tracking, and cleanup symmetry on exceptions. Per-UID and per-PID behavior diverge significantly; bugs can hide in one branch only. Pointer-identity keys for channel configs/event configs assume stable config object lifetimes.

Study notes: the most valuable reading path is `create_channel()` → `synchronize_app()` → `_find_or_create_app_session()` → `_create_app_channel()` → `_create_channel_per_uid/_per_pid()`. The other major concept is that the orchestrator owns long-lived session-level structures, while `ust-app.cpp` owns application registration and teardown plumbing.
