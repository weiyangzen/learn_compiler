# Research: sources/perfetto/src/trace_redaction/trace_redactor.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/trace_redactor.cc`
- Purpose: orchestrates full trace redaction by mmap-loading the source trace, running collectors, builders, and per-packet transforms, then writing a new trace file.
- Pipeline mechanics: `Collect` runs every collector over every packet with `Begin/End`; `Redact` then executes all builders once; `Transform` serializes each surviving packet back into a one-packet `Trace` wrapper before appending to the destination file.
- Default pipeline assembly in `CreateInstance`: optional `VerifyIntegrity`; collectors for package uid, timeline, frame cookies, system info, clocks; builders for frame-cookie reduction, synthetic threads, allowlists; transforms for broadphase filtering, ftrace filtering, frame filtering, package pruning, perf pruning, process stats scrubbing, two-stage sched/process redaction, thread merging, process-tree reduction/addition, and final empty-ftrace cleanup.
- Dependencies/integration: tightly couples the primitive ordering; uses `ScopedMmap`, `TraceBlobView`, `protozero::HeapBuffered`, and many redaction components from neighboring files.
- Risks/study notes: ordering is semantically significant and documented inline; `Transform` stops applying further transforms once a packet becomes empty; `Build` is declared in the header but the `.cc` currently inlines builder execution inside `Redact` instead of calling a separate method.
