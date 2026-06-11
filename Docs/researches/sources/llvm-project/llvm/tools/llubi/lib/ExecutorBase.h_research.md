# Research: sources/llvm-project/llvm/tools/llubi/lib/ExecutorBase.h

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/ExecutorBase.h`
Declares reusable execution scaffolding. `Frame` models call state (BB/PC, local value map, allocas, callee staging), `ExecutorBase` owns current-frame state plus exit status, and `DiagnosticReporter` implements RAII-based message emission for UB/errors. Integration role is shared substrate for `InstExecutor` and libcalls; study note: the frame state machine (`Entry`/`Running`/`Pending`/`Exit`) is key to understanding the non-recursive interpreter loop.
