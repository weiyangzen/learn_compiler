# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-index.hpp`
- Purpose: declares the metadata lookup index and documents why it exists.
- Important symbols/configuration: `_per_uid_key` combines `(recording_session_id, abi_bitness, app_uid)`; `_per_uid_key_hasher` uses a golden-ratio combine; per-PID key is just `app_session_id`.
- Dependencies/integration: designed around consumer daemon metadata request message fields and orchestrator registration/unregistration points.
- Risks/study notes: comments explicitly call out deadlock avoidance with consumer metadata pulls and the inability to derive an `ltt_session` from per-PID session ids.
