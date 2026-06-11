# Research: sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.h`
- Purpose: declares thread wrapper plus resizable task-pool abstraction used by the orchestrator.
- Important symbols/config: `ThreadWithContext` owns `grpc::ClientContext`, `std::thread`, cancel flag, and cancellation helpers; `ResizableTaskPool` stores the callback and vector of contextual threads.
- Dependencies/integration: tightly coupled to gRPC cancellation through `ClientContext::TryCancel`.
- Risks/study notes: `Cancel()` dereferences `client_context` without null check, so callers rely on thread code having already installed a context before shrink/cancel. The header comments clarify fair-share preemption is the design goal.
