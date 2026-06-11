# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-movbe.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-movbe.s`
- Purpose: small SLM regression for byte-swap move instructions across 16/32/64-bit widths.
- Important configuration: each width has both store and load forms; `RUN` uses `-instruction-tables`.
- Important symbols/data: all forms are `1` uOp with throughput `1.00`; loads have latency `4`, stores latency `1`. Resource checks show each instruction consumes both integer execution resources and memory pipeline pressure.
- Dependencies: `llvm-mca` SLM move/load-store modeling plus MOVBE opcode support.
- Integration role: validates that MOVBE is treated as a first-class cheap move on SLM rather than decomposed into explicit byte-swap plus load/store costs.
- Risks/study notes: uniformity across widths suggests backend cost tables ignore width-specific penalties here; any future width split would touch multiple lines.
