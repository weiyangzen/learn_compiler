# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/int-to-fpu-forwarding-1.s`
Purpose: four `LLVM-MCA-BEGIN/END` regions test integer-to-XMM insert instructions `vpinsrb/w/d/q` in isolation. All regions check the same shape: 2 uOps, 12-cycle latency, 1.5 throughput, identical FPU resource pressure, so the file is mainly a consistency regression across element widths/encodings. Risk: duplicated expectations may hide intended per-op differences if the model evolves.
