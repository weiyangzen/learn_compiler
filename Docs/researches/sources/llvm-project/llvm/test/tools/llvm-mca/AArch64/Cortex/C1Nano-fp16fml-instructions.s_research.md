# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fp16fml-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fp16fml-instructions.s`
- Purpose: auto-generated instruction-table regression for FP16 fused multiply-long variants (`fmlal`, `fmlal2`, `fmlsl`, `fmlsl2`) on C1 Nano.
- Configuration: RUN reads `../Inputs/fp16fml-instructions.s`; the visible extra line `-instructions.s | FileCheck %s` is a suspicious non-comment artifact in the test source.
- Important symbols: lane and full-vector forms are all modeled identically at `1` uOp, `Latency 4`, `RThroughput 0.50`, using only `C1NanoUnitVMAC0/1` with even split.
- Integration role: validates LLVM’s per-op scheduling/resource model for FEAT_FP16FML-style vector MAC instructions on this CPU target.
- Risks: the stray `-instructions.s | FileCheck %s` line looks malformed and could indicate a generation/editing artifact; assertions are otherwise very sensitive to VMAC mapping changes.
- Study notes: LLVM collapses all visible shape variants onto the same microarchitectural cost, so the scheduler distinguishes opcode class, not lane-selection form.
