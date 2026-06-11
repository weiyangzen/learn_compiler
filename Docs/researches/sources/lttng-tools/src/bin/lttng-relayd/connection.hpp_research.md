# Research: sources/lttng-tools/src/bin/lttng-relayd/connection.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/connection.hpp`
- Purpose: defines `relay_connection`, the per-socket state object used by relayd for control, data, and live-viewer connections; it is also the queue element passed between live listener/dispatcher/worker threads.
- Important symbols: `connection_type`; per-protocol receive state enums/unions for data/control sockets; `sock`, `session`, `viewer_session`, negotiated `major/minor`, `version_check_done`, `urcu_ref ref`, socket-hashtable node `sock_n`, and `protocol.{data,ctrl}` state including a dynamic reception buffer for control.
- Dependencies/integration: depends on `session.hpp`, relay/sessiond wire headers, URCU lists/queues, and `lttng_ht`; comments explicitly document a single-thread-access assumption for ordinary relay connections and a separate live-worker-only access pattern for live client connections.
- Risks/study notes: correctness depends heavily on `type` matching the active union members and on external adherence to the single-thread rule; `session`/`viewer_session` are only valid for specific connection types; `socket_ht` is marked as a `HACK`, suggesting lifetime coupling to the containing hash table.
