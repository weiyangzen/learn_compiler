# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVPromoteConstant.cpp

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVPromoteConstant.cpp`
- Purpose/integration: `ModulePass` that hoists multiple illegal `double` immediates into a per-function internal global array, replacing literal uses with loads.
- Key symbols/config: `RISCVPromoteConstant`, stats `NumPromoted`/`NumPromotedUses`, dependency on `TargetPassConfig` to obtain `TargetMachine` and per-function `RISCVSubtarget`/`RISCVTargetLowering`.
- Core logic/deps: skips `optnone`, `optsize`, non-RV64-like targets lacking legal `f64`/`i64`; scans instructions for `ConstantFP` operands where `isFPImmLegal(..., f64)` is false; excludes intrinsic operands marked `ImmArg`; requires at least two distinct promotable constants; creates `.promoted_doubles.<func>` global array and caches one load per `(constant, basic block)`.
- Risks/study notes: transformation aborts on `catchswitch` because there is no safe insertion point, and does so after scanning, so partial work must remain unapplied until that point. PHI uses are handled by loading in predecessor blocks. This pass trades constant-pool references for explicit globals/loads, so code-size and placement behavior are target-sensitive.
