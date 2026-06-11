# Research: sources/perfetto/include/perfetto/base/task_runner.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/task_runner.h`
- Pure virtual interface for posting immediate/delayed tasks and file-descriptor watches on a single logical sequence, with `RunsTasksOnCurrentThread()` for same-sequence optimization.
- Integration is central to embeddable runtime scheduling and IPC watch delivery. Study note: comments state tasks are never run synchronously from `PostTask`, which is an important contract for callers.
