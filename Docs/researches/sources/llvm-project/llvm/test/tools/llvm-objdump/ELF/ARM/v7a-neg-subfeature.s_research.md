# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-neg-subfeature.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v7a-neg-subfeature.s`
Purpose: large negative matrix ensuring EABI attributes can disable VFP3, NEON, FP16, and hardware divide even when command-line `-mattr` enabled them at assembly. Symbols `vfp2`, `vfp3`, `neon`, `fp16`, `div_arm`, `div_thumb` isolate each feature. Integration role is feature-policy precedence at disassembly; risk is that one attribute decoder bug can surface as many false positives.
