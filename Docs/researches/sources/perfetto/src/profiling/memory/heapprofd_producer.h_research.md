# Research: sources/perfetto/src/profiling/memory/heapprofd_producer.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_producer.h`
- Purpose: declares `HeapprofdProducer`, its socket delegate, per-process/per-data-source state, and the config-to-client translation helper.
- Important symbols: `HeapprofdMode { kCentral, kChild }`; nested `ProcessState::HeapInfo` containing `HeapTracker`, heap name, current/original sampling intervals; nested `DataSource` with trace writer, config, client config, rejected/signaled PIDs, interning state, guardrail config, dump scheduling state.
- Dependencies: tracing core interfaces, socket/event-loop types, `bookkeeping.h`, `bookkeeping_dump.h`, `system_property.h`, `unwinding.h`, `unwound_messages.h`.
- Integration role: makes the producer’s ownership graph explicit: endpoint and global callstack trie outlive all data sources; task runner drives reconnects/dumps; unwind workers callback back into the producer.
- Risks: large mutable state surface with raw ordering assumptions. The header notes child mode has special invariants but does not fully encode them in types.
- Study notes: `MaybeFinishDataSource` is the key teardown gate: a data source only dies when shutting down and both `process_states` and `rejected_pids` are empty.
