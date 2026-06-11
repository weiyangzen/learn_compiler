# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-vaes.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-vaes.s`
- Purpose: checks AVX-encoded AES round instructions on YMM registers for Lunarlake.
- Important config/symbols: covers `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`; all are 3-cycle latency in register form and 11-cycle in memory form.
- Dependencies: `llvm-mca` with `-mcpu=lunarlake`; `FileCheck`; AVX/YMM instruction support in the backend.
- Integration role: focused regression for vector AES modeling, distinct from legacy AES/SSE forms.
- Risks: only YMM forms are covered here; changes specific to XMM/ZMM widths would not be caught by this file.
- Study notes: compute pressure is entirely on vector ports 00/01, with memory forms adding load-port 20/21/22 pressure and slightly worse throughput.
