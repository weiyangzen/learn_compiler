# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-6.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-6.s`
- Purpose: tests partial-register false dependencies when `lzcntw` uses folded memory operands.
- Configuration: `-iterations=1500 -timeline -timeline-max-iterations=4`.
- Sequence:
  - `imull %edx, %ecx`
  - `lzcntw (%rsp), %cx`
  - `lzcntw 2(%rsp), %cx`
- Important checks:
  - `imull` is `1` uOp, latency `3`.
  - Each memory `lzcntw` is `2` uOps, latency `6`, `MayLoad=*`.
  - Commented intent: false dependency is on `%ecx/%cx`, but the folded load can start immediately; the timeline reflects load progress overlapping while destination completion still serializes.
  - Resource pressure splits the two loads across `ZnAGU0` and `ZnAGU1`.
- Integration role: validates interaction between dependency tracking and folded-load scheduling, not just raw register hazards.
- Risks:
  - Fragile to changes in load folding, AGU assignment, or memory-op uOp decomposition.
  - Stack-address form `(%rsp)` / `2(%rsp)` matters because it keeps the test focused on register overlap rather than addressing complexity.
- Study notes: this is the strongest “dependency does not block memory-side work” example in the partial-reg set.
