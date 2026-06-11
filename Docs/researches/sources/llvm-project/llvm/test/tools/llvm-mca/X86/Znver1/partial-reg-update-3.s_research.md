# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-3.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-3.s`
- Purpose: steady-state test showing false dependency on `%dx` limiting ILP.
- Configuration: `-iterations=1500 -timeline -timeline-max-iterations=6`.
- Sequence:
  - `addw %cx, %dx`
  - `movw %ax, %dx`
  - `xorw %bx, %dx`
- Important checks:
  - All three instructions are `1` uOp, `1` cycle latency, `0.25` throughput individually.
  - Despite that, total cycles are `4503` for `4500` instructions: nearly one instruction retired per cycle because `%dx` chains them.
  - Resource pressure is evenly spread across `ZnALU0..3`, so the bottleneck is dependency tracking, not ports.
- Integration role: confirms `llvm-mca` models false deps for narrow writes even for a `movw` that would otherwise look cheap.
- Risks: if partial-register merge logic changes, timeline spacing and average wait times will shift.
- Study notes: useful contrast case for tests where 32-bit writes break false dependencies.
