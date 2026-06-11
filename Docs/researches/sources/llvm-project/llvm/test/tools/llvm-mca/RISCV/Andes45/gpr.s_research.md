# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/gpr.s

Source group: `group-007066-c73bdaf16d42`
Grouped report: `Docs/researches/groups/group-007066-c73bdaf16d42_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Andes45/gpr.s`
- Purpose: broad RISC-V Andes45 test for general-purpose, memory, atomic, CSR, and bit-manipulation instructions, plus timeline behavior under mixed dependencies and long-latency divides.
- Important symbols/configuration: `-mtriple=riscv64 -mcpu=andes-nx45 -mattr=+b,+zbc -timeline -iterations=1`. The source is structured by comment blocks: dual-ALU dispatch, dependent ALU ops, shifts, MDU, memory, atomic memory, CSR, and bitmanip.
- Dependencies: relies on Andes45 backend models for ALU, LSU, MDU, CSR, and enabled bitmanip extensions `+b,+zbc`. `FileCheck` validates totals, per-instruction metadata, resource pressure, truncated timeline output, and average wait times.
- Integration role: this is a coverage-heavy backend conformance test ensuring many scalar opcodes map to the right resource classes (`Andes45ALU`, `Andes45LSU`, `Andes45MDU`, `Andes45CSR`) and that feature-gated instructions are accepted with the expected scheduling properties.
- Risks: high maintenance surface because 42 instructions are locked to exact latencies and unit assignments. The timeline is intentionally truncated due to long `div/divw`; if truncation thresholds or formatting change, the test will fail even if scheduling remains correct.
- Study notes: good reference for extension-sensitive MCA testing. The resource-pressure table shows the whole block is dominated by `Andes45MDU` and secondarily by `Andes45LSU`, which explains the large block throughput despite many 1-cycle ALU ops.
