# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleZb.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleZb.td`
Purpose: shared schedule namespace for scalar bit-manipulation extensions (`Zba`, `Zbb`, `Zbc`, `Zbs`, `Zbkb`, `Zbkx`) plus unsupported fallbacks.

Important symbols/configuration: defines write/read pairs such as `WriteSHXADD`/`ReadSHXADD`, `WriteRotateImm`, `WriteCLZ`, `WriteCLMUL`, `WriteSingleBit`, `WriteBREV8`, `WritePACK`, `WriteXPERM`. Unsupported multiclasses emit empty resources and zero read-advance for each subextension family separately.

Dependencies: included by `RISCVSchedule.td`; consumed by CPU-specific schedule models such as NanHu, which map some of these ops to ALU versus MDU resources with different latencies.

Integration role: decouples instruction definitions and CPU models from individual bitmanip schedule naming, allowing per-core schedule tuning by extension subgroup.

Risks: `ReadSingleBit` covers both normal and extract forms in comments, but writes split `WriteBEXT`/`WriteBEXTI`; CPU models must remain internally consistent when assigning latencies/resources. Otherwise this is straightforward symbol plumbing.

Study notes: compare with NanHu to see how a CPU can treat some Zbb/Zbs ops like simple ALU ops while routing population-count/CLZ/CTZ/CLMUL/XPERM to a multiply/divide-style unit.
