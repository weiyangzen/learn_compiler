# Research: sources/mold/third-party/tbb/test/conformance/conformance_resumable_tasks.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_resumable_tasks.cpp`
Purpose: validates resumable-task suspend/resume behavior for asynchronous external resume and parallel resume fan-out. Important symbols are the thread-local `mLocal`, `oneapi::tbb::task::suspend`, `resume`, and `task_group` orchestration in the second test.
Dependencies/integration: conditionally compiled away on Win8 UI, Android, and `WINAPI_FAMILY` builds; otherwise it uses `oneapi/tbb/task.h`, `task_group.h`, and `std::thread`. Risks/study notes: both tests assert “same thread is expected” via the thread-local flag after suspension, so they are probing scheduler contract details that may be subtle on different platforms.
