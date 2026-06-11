# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-gfni.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-gfni.s`
Purpose: non-AVX GFNI regression for two-operand XMM forms. Important coverage: `gf2p8affineinvqb`, `gf2p8affineqb`, and `gf2p8mulb` with register and memory sources; affine ops are 5-cycle reg latency and `mulb` is 1-cycle, all at 0.50 throughput. Dependencies/integration: complements the AVX GFNI file by checking the legacy/two-operand instruction family. Risks/study notes: this file is useful for catching accidental convergence between legacy GFNI and AVX GFNI encodings, since syntax and operand structure differ even when resource use is similar.
