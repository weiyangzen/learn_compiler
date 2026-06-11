# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-5.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/partial-reg-update-5.s`
- Purpose: minimal single-instruction reproduction of a Zen 1 partial-register stall case.
- Configuration: `-iterations=1500 -timeline -timeline-max-iterations=8`.
- Instruction: `lzcntw %ax, %bx`.
- Important checks:
  - Modeled as `1` uOp, `2` cycles latency, `0.25` throughput.
  - Total cycles `1504` for `1500` iterations indicate near-throughput steady state overall.
  - Timeline still shows growing scheduler wait (`4.0` average), documenting the stall characteristic even in isolation.
- Dependencies/integration: exercises narrow destination dependency rules without interference from surrounding instructions.
- Risks: the comment `## partial register stall.` is the semantic anchor; if the backend starts treating this as dependency-free, the whole test intent changes.
- Study notes: useful baseline before reading the multi-instruction partial-register tests.
