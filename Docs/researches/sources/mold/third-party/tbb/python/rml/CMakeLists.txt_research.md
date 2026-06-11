# Research: sources/mold/third-party/tbb/python/rml/CMakeLists.txt

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/rml/CMakeLists.txt`
- Purpose: builds `irml`, a Python-side IPC coordination helper library for Linux.
- Important symbols/configuration: target `irml` from TBB internal sources plus `ipc_server.cpp`/`ipc_utils.cpp`; `VERSION 1`; installs into component `tbb4py`.
- Dependencies/integration role: links `Threads::Threads` and TBB internal link flags/libs; `python_build` depends on it on Unix non-Apple.
- Risks/study notes: pulls internal TBB implementation files into a side library, so ABI and internal-source drift are real maintenance risks.
