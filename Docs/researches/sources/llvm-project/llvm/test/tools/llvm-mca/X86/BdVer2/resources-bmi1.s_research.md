# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-bmi1.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-bmi1.s`
- Purpose: regression test for `llvm-mca` BdVer2 scheduling/resource modeling of BMI1 instructions across register and memory forms.
- Important symbols/configuration: `RUN` fixes `-mtriple=x86_64-unknown-unknown -mcpu=bdver2 -instruction-tables`; `CHECK` asserts per-instruction `#uOps`, latency, reciprocal throughput, load/store flags, and resource pressure. Cases cover `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` in 16/32/64-bit forms.
- Dependencies/integration role: depends on stable `llvm-mca` table output and the BdVer2 processor model’s resource names (`PdEX0`, `PdEX1`, `PdLoad`, `PdAGLU01`). This is a target-specific regression test, not executable program logic.
- Risks: changes to instruction naming, output formatting, or BdVer2 scheduling data will break checks. `bextr`/`bls*`/`tzcnt` have materially different uOp counts and port usage from `andn`, so small itinerary edits can cascade.
- Study notes: register `andn` is modeled as 1 uOp, latency 1; most other BMI1 ops here are 2 uOps. Memory forms consistently add AGU/load pressure and push latency to 5 or 6. `tzcnt` is notable for using only `PdEX0` in the pressure table, unlike most of the other BMI1 ops that split across `PdEX0`/`PdEX1`.
