# Research: sources/llvm-project/llvm/lib/Target/X86/X86CmovConversion.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CmovConversion.cpp`
- Profitability-driven Machine SSA pass that converts eligible X86 `CMOV` groups into diamond CFG with a conditional branch plus PHIs, primarily for innermost loops where branch speculation beats serialized conditional moves.
- Important knobs are `-x86-cmov-converter`, `-x86-cmov-converter-threshold`, `-x86-cmov-converter-force-mem-operand`, and `-x86-cmov-converter-force-all`; `collectCmovCandidates` groups consecutive CMOVs sharing one EFLAGS def, `checkForProfitableCmovCandidates` uses sched-model latency and mispredict penalty, and `convertCmovInstsToBranches` rewrites CFG, optionally unfolding memory-operand CMOVs into explicit false-path loads.
- Risks and study notes: normal profitability mode excludes load CMOVs unless forced, rejects zero-extension-sensitive uses (`SUBREG_TO_REG`), and only handles same/opposite conditions in consecutive groups; it also short-circuits entirely when SelectOptimize is enabled, so pipeline context matters.
