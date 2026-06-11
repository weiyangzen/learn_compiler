# Research: sources/llvm-project/llvm/test/TableGen/riscv-target-def.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/riscv-target-def.td`
Purpose: end-to-end test for `-gen-riscv-target-def` output covering supported extensions, experimental extensions, implied extensions, profiles, processor macros, and extension bitmasks. Important symbols include `RISCVExtension`, `RISCVExperimentalExtension`, `RISCVProfile`, `RISCVProcessorModel`, concrete features like `FeatureStdExtI/F/Zicsr/Zifencei/Zidummy`, profiles, processor defs, and duplicate negative-directive error under `DUPLICATE`. Risks/study notes: this is generator-contract coverage for ABI-/subtarget-relevant tables; naming, version ordering, implied-feature relationships, and directive collision diagnostics all matter downstream.
