# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx90a-mfma.s

Source group: `group-007059-27c0757fc52c`
Grouped report: `Docs/researches/groups/group-007059-27c0757fc52c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx90a-mfma.s`
Purpose: a focused `llvm-mca` test for `gfx90a` MFMA double-precision instructions, comparing AGPR-destination and VGPR-destination forms.

Important symbols/configuration: `RUN` uses `-mtriple=amdgcn -mcpu=gfx90a --timeline --iterations=1`. The four tested opcodes are `v_mfma_f64_4x4x4f64` and `v_mfma_f64_16x16x4f64`, each emitted once with `a[...]` and once with `v[...]` accumulators/destinations.

Dependencies: depends on the AMDGPU assembler accepting MFMA syntax and on `llvm-mca`’s gfx90a scheduling model. `FileCheck` asserts latency `8/12`, throughput `4/8`, and resource pressure on `HWVALU`.

Integration role: this is a narrow opcode-model test ensuring `llvm-mca` assigns the same scheduling characteristics to AGPR and VGPR forms of these MFMA instructions.

Risks: coverage is intentionally small; it checks only F64 MFMA forms and only instruction/resource tables, not totals or a timeline. If MFMA execution moves from `HWVALU` to another modeled unit, this test will fail immediately.

Study notes: the main signal is that operand-bank differences (`a[...]` vs `v[...]`) do not change the reported latency/throughput in this model.
