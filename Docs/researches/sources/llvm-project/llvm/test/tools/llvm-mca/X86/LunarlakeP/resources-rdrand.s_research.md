# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-rdrand.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-rdrand.s`
- Purpose: validates Lunarlake handling of hardware RNG `rdrand` in 16/32/64-bit forms.
- Important config/symbols: all forms are marked side-effecting (`U`), 1 uOp, latency `100`, throughput `0.17`.
- Dependencies: `llvm-mca` Lunarlake model and generated `FileCheck` expectations.
- Integration role: protects special-instruction modeling for entropy-producing instructions that do not behave like normal ALU ops.
- Risks: the `100` latency is likely a conservative/model placeholder rather than a microarchitectural constant; backend changes will alter this file quickly.
- Study notes: pressure is evenly spread across scalar ports 00-05, indicating generic serialization-style accounting rather than normal execution-port specialization.
