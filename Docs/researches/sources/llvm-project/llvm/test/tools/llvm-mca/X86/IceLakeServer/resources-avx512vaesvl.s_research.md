# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vaesvl.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vaesvl.s`
Purpose: VL companion to the ZMM VAES test, ensuring XMM and YMM forms keep the same Ice Lake performance model.
Important symbols/configuration: Same four VAES mnemonics as above, each tested for XMM and YMM register/memory forms. All visible variants share the same expectations as ZMM: `1` uOp, `4` cycle latency, `1.00` throughput for register; `2` uOps, `10` cycle latency for memory.
Dependencies/integration: Guards the VL encodings and helps ensure backend scheduling does not accidentally diverge by width.
Risks: Since XMM and YMM forms are asserted identically, the test will not detect a width-specific cost split unless the tables change and the assertions are regenerated. No mask coverage is present.
Study notes: This is effectively a width-consistency check for VAES on Ice Lake rather than a broad feature matrix.
