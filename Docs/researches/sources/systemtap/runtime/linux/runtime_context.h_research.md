# Research: sources/systemtap/runtime/linux/runtime_context.h

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/runtime_context.h`
- Manages per-CPU `struct context *` storage used by probe handlers. Allocation happens once for currently online CPUs; later hotplugged CPUs are intentionally ignored.
- Key symbols: `_stp_contexts_busy_ctr`, `DEFINE_PER_CPU(struct context *, contexts)`, `_stp_runtime_contexts_alloc/free`, `_stp_runtime_entryfn_get_context/put_context`, and `_stp_runtime_context_wait`.
- Locking model: preemption is disabled before per-CPU lookup; `_stp_contexts_busy_ctr` guards teardown vs. readers, while each context’s `busy` atomic prevents concurrent reuse of one CPU context.
- Integration role: entry paths acquire a context via `_stp_runtime_entryfn_get_context()`, and shutdown waits until all contexts become idle before freeing per-CPU allocations.
- Risks/study notes: online-only allocation means CPU hotplug after init yields `NULL` context and silently drops work. Shutdown can livelock on stuck contexts; optional `STAP_OVERRIDE_STUCK_CONTEXT` breaks safety to force unload after 10 seconds.
