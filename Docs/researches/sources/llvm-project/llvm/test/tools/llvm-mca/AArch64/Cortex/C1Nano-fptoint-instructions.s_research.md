# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fptoint-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-fptoint-instructions.s`
- Purpose: instruction-table regression for floating-point rounding-to-integer vector instructions (`frint32x/z`, `frint64x/z`) on C1 Nano.
- Configuration: RUN consumes `../Inputs/fptoint-instructions.s`; like the FP16FML file, this source also shows a stray `-instructions.s | FileCheck %s` artifact.
- Important symbols: all `2d`, `2s`, and `4s` forms are modeled the same: `1` uOp, `Latency 4`, `RThroughput 0.50`, pressure split across `C1NanoUnitVALU0/1`.
- Integration role: protects the cost model for vector FP-to-int rounding instructions, which matter for scheduling and machine-model analysis rather than functional lowering.
- Risks: malformed visible text suggests a generated-file glitch; the test only covers vector forms visible in the checks and does not document scalar behavior.
- Study notes: unlike MAC-heavy FP ops, these are plain vector-ALU consumers, not VMAC users.
