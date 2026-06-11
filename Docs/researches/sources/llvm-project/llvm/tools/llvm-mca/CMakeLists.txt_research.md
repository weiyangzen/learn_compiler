# Research: sources/llvm-project/llvm/tools/llvm-mca/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/CMakeLists.txt`
- Purpose: build recipe for `llvm-mca`.
- Important symbols/config: links asm parser/MCA/descs/disassemblers/infos plus `MCA`, `MC`, `MCParser`, `Support`, `TargetParser`; lists driver plus analysis/view sources.
- Dependencies: `AllTargetsMCAs` is notable because it provides target-specific `CustomBehaviour` and instruction post-processing.
- Integration role: builds the performance-analysis tool and exposes `LLVM_MCA_SOURCE_DIR` for source-relative use elsewhere.
- Risks: target-specific MCA behavior depends on correct registration in linked components.
- Study notes: the file layout shows separation between region parsing, reporting, and individual view implementations.
