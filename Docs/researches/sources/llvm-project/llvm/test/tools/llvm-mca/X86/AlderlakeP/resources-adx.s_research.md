# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-adx.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-adx.s`
- Purpose: instruction-table/resource test for Alder Lake ADX instructions `adcx` and `adox`, register and memory forms, 32-bit and 64-bit.
- Important symbols/config: `-instruction-tables`; checks uOps/latency/throughput plus per-port resource pressure.
- Dependencies: x86 ADX decoder/scheduler model, `llvm-mca`, FileCheck, Alder Lake port map.
- Integration role: validates that register forms are single-uOp ALU ops and memory forms add the expected load-side port usage.
- Risks: port-distribution checks are fine-grained and can change with scheduler-model tuning even if headline latency stays constant.
- Study notes: register forms are `1` uOp, latency `1`, throughput `0.50`; memory forms are `2` uOps, latency `6`, and add pressure on load-related ports (`02/03/10`) while keeping ALU pressure on ports `00` and `06`.
