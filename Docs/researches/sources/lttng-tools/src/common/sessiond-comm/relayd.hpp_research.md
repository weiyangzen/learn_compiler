# Research: sources/lttng-tools/src/common/sessiond-comm/relayd.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/relayd.hpp`
Defines the packed relay daemon wire protocol and versioned payload layouts. Important symbols include protocol version constants, relay command headers/data headers, stream/session status replies, versioned `add_stream` and `create_session` payloads, index transport structs, trace chunk commands, and configuration query/reply messages.
Dependencies include `common/index/ctf-index.hpp`, `common/optional.hpp`, `common/uuid.hpp`, and `lttng/lttng.h`. Flexible arrays and `LTTNG_OPTIONAL_COMM(...)` are used extensively for ABI-stable optional fields.
Integration role is high-stakes cross-process/network ABI. Risks are explicitly documented: backward compatibility around mispacked `new_chunk_id` in `lttcomm_relayd_rotate_streams`, version-conditional struct sizing via `lttcomm_relayd_index_len()`, and many variable-length name/path payloads that require exact size accounting.
