# Research: sources/mold/third-party/tbb/python/rml/ipc_utils.h

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/rml/ipc_utils.h`
- Purpose: declares the IPC utility helpers used by the Python RML server.
- Important symbols/configuration: `get_shared_name`, `get_num_threads`, `get_enable_flag`.
- Dependencies/integration role: bridges `ipc_server.cpp` to the helper implementation.
- Risks/study notes: interface is intentionally narrow; ownership of returned `char*` is manual and inferred from implementation.
