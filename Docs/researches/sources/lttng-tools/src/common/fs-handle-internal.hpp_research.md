# Research: sources/lttng-tools/src/common/fs-handle-internal.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/fs-handle-internal.hpp`
- Purpose: defines the internal virtual-interface shape for filesystem handles.
- Important symbols/config: `fs_handle` stores callback pointers `get_fd`, `put_fd`, `unlink`, `close`; comments explain daemon-specific implementations and fd-tracker-aware behavior.
- Dependencies/integration/risks: this is the ABI between generic file helpers and daemon-specific handle implementations. Risks are classic vtable-style ones: null or mismatched callbacks would crash generic wrappers.
