# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_controller.h

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_controller.h`
Declares the `FtraceController` API and its nested `Observer` plus per-instance state struct. Important responsibilities surfaced here are adding/starting/removing data sources, forcing flushes, dumping stats, weak-pointer access, instance path validation, and kernel-version polling checks. `FtraceInstanceState` bundles `Tracefs`, translation table, muxer, per-CPU readers, started data-source set, optional CPU0 stats fd, and buffer-watch state. Integration role: this is the top-level runtime manager used by producers/data sources to share ftrace safely. Study note: the header makes the layering clear: controller owns global orchestration, muxer owns kernel config unioning, data sources own session-local metadata/writers.
