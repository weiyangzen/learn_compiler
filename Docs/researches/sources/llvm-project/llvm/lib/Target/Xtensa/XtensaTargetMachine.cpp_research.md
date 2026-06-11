# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.cpp`
- Registers the Xtensa target, chooses relocation defaults (`Static` for JIT or unspecified RM), creates per-function subtargets keyed by `target-cpu`/`target-features`, and defines the Xtensa pass pipeline.
- Integration details: `createMachineFunctionInfo` returns `XtensaMachineFunctionInfo`, `addInstSelector()` installs `createXtensaISelDag`, `addIRPasses()` forces atomic expansion, and `addPreEmitPass()` adds branch relaxation; study note: subtarget caching uses concatenated `CPU + FS` as the map key, which is simple but opaque.
