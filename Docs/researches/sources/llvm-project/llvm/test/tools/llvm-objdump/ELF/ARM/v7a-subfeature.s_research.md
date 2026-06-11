# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-subfeature.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-subfeature.s`
Purpose: positive version of the above, with attributes explicitly permitting VFP3, Advanced SIMD with fp16, and ARM divide. Important config is the three `.eabi_attribute` lines and exact expected mnemonics. Integration role is verifying object attributes unlock advanced ARMv7-A instructions; risk is encoding/pretty-print churn.
