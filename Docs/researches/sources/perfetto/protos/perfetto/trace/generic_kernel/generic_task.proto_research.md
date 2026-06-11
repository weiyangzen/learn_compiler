# Research: sources/perfetto/protos/perfetto/trace/generic_kernel/generic_task.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/generic_kernel/generic_task.proto`
Generic task/process model for kernels without native sched/ftrace parity. Key symbols are `GenericKernelTaskStateEvent` with `TaskStateEnum`, `GenericKernelTaskRenameEvent`, and incremental `GenericKernelProcessTree` with nested `Thread` and `Process` messages. Integration role is portable task-state reconstruction; risks are lossy mapping from native kernel states and explicit note that consecutive `RUNNING` states imply potential data loss.
