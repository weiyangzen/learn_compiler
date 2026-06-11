# Research: sources/systemtap/runtime/linux/task_finder2.c

Source group: `group-007657-7e512726aee1`
Grouped report: `Docs/researches/groups/group-007657-7e512726aee1_research.md`

## `sources/systemtap/runtime/linux/task_finder2.c`
- Main process-tracking engine built on `stp_utrace.c`, syscall hooks, VMA inspection, and deferred `task_work`.
- Central type is `struct stap_task_finder_target`: identifies a target by pid, procname, or build-id and carries callbacks for process lifecycle plus `mmap`, `munmap`, and `mprotect`.
- Major subsystems: target registration/deduplication (`stap_register_task_finder_target`), utrace attach/detach helpers, callback fanout, build-id verification, deferred task_work queueing, syscall entry/exit tracking for mapping changes, startup enumeration (`stap_start_task_finder`), post-init “poke” pass, and shutdown (`stap_stop_task_finder`).
- Integration role: this is the bridge that lets user-space probes, mmap-aware uprobes, and process begin/end hooks track relevant tasks dynamically and safely across clone/exec/death.
- Risks/study notes: very stateful and concurrency-heavy. It mixes RCU, task locks, mmap locks, atomic state, spinlocks, mutexless target list mutation assumptions, and deferred work to avoid sleeping in tracepoint/RCU contexts. Build-id matching for shared libraries is intentionally delayed to quiesced process context.
