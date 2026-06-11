# Research: sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/sessiond-comm/sessiond-comm.hpp`
Large internal protocol header for liblttng/libust/sessiond/consumerd communication. It defines sessiond command enums, relayd command enums, consumer command enums, socket domain/protocol enums, return codes, many packed request/reply structs, formatter specializations for logging, and exception type `lttng::consumerd::commands::exceptions::error`.
Important ABI surfaces are `lttcomm_session_msg`, `lttcomm_lttng_msg`, `lttcomm_consumer_msg`, `lttcomm_consumer_status_msg`, packed optional fields, flexible-array members, and protocol constants like `LTTNG_FILTER_MAX_LEN` and `LTTNG_SESSION_DESCRIPTOR_MAX_LEN`.
Integration role is foundational binary IPC ABI. Risks: enormous union-based message shapes are version-fragile, structure packing is mandatory, comments describe legacy/deprecated paths, and adding/reordering enum values affects stringification, validation, and remote compatibility.
