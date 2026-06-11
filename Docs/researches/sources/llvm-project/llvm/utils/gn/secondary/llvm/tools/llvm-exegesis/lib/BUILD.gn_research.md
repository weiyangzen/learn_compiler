# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-exegesis/lib/BUILD.gn`
Purpose: defines shared `LLVMExegesis` library. Key symbols: sources for benchmarking runners, assembler/disassembler helpers, LLVM state, sched-class resolution, snippet generation, subprocess memory, validation events; deps on Analysis, CodeGen, GlobalISel, ExecutionEngine/Orc/RuntimeDyld, IR, MC, MCA, Object/YAML, Support, TargetParser, plus `targets_with_exegesis`. Integration: reusable core under the `llvm-exegesis` executable and target add-ons. Risks/study: target-specific exegesis libs are appended dynamically from config helpers.
