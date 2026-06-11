# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/TargetSelect.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/TargetSelect.h`
- Purpose: declares/defines bulk initialization of compiled-in exegesis targets.
- Important symbols: per-target `Initialize${TargetName}ExegesisTarget()` declarations and inline `InitializeAllExegesisTargets()`.
- Dependencies: generated from `llvm/Config/TargetExegesis.def`.
- Integration role: used by the driver before creating `LLVMState` so the registry can resolve the host/selected triple.
- Study notes: this mirrors LLVM’s broader target-init pattern but for exegesis-specific backends.
