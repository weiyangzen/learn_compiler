# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-4.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-4.s`
- Purpose: similar Zen 1 partial-register test, but with `imulw` feeding a false dependency on `%bx`.
- Configuration: `-iterations=1500 -timeline -timeline-max-iterations=7`.
- Sequence:
  - `imulw %ax, %bx`
  - `lzcntw %ax, %bx`
  - `addw %cx, %bx`
- Important checks:
  - `imulw` latency `3`, throughput `1.00`; `lzcntw` latency `2`; `addw` latency `1`.
  - Total cycles `7503` for `4500` instructions show heavy serialization.
  - Resource pressure shows `imulw` consuming `ZnMultiplier` plus `ZnALU1`; `lzcntw`/`addw` stay on ALUs.
- Integration role: validates that a later 16-bit destination write cannot overlap with an earlier producer of the full overlapping register state.
- Risks: model changes in `imulw` port usage or partial-register dependency merging will invalidate both tables and timeline.
- Study notes: this file isolates dependency effects from uOp count inflation; every instruction is still `1` uOp.
