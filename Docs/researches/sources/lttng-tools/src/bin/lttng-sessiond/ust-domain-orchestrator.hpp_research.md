# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.hpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-domain-orchestrator.hpp`
Purpose: declaration of the UST session-domain orchestrator, its exceptions, ownership model, public control surface, and internal indexing structures.

Important symbols/configuration: custom exception types/macros such as `buffer_type_mismatch`, `event_enable_failure`, `metadata_regeneration_unsupported`; public operations mirror session lifecycle and configuration verbs; internal maps distinguish per-UID trace classes/stream groups from per-PID trace classes/stream groups; `_consumer_stream_group_descriptor` abstracts both data and metadata channels for bulk operations; stub class under `!HAVE_LIBLTTNG_UST_CTL` aborts if reached.

Dependencies/integration: inherits generic `sessiond::domain_orchestrator`; includes recording-channel config, UST stream-group and trace-class types, and command-layer result structs. This header defines the architectural boundary that other session code targets.

Risks: interface is broad and stateful, so misuse of lock preconditions or ownership assumptions would surface only in implementation. The stub build path compiles but intentionally aborts, so runtime selection must remain correct.

Study notes: this header is worth reading before the `.cpp` because it explains the split between per-UID and per-PID maps and documents several important invariants in comments.
