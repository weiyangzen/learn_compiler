# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-aes.s

Source group: `group-007172-35de0162128f`
Grouped report: `Docs/researches/groups/group-007172-35de0162128f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-aes.s`

Purpose: instruction-table coverage for Zen 4 AES-family instructions, validating register and memory forms for execution cost and FP/load resource assignment.

Important symbols/configuration:
- `RUN:` uses `llvm-mca -instruction-tables`.
- Covered instructions:
  - `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`
  - `aeskeygenassist $22, ...`
- Register forms: `1` uOp, latency `4`, throughput `0.50`.
- Memory forms: `1` uOp, latency `11`, throughput `0.50`, `MayLoad`.

Dependencies/integration role:
- Depends on Zen 4 AES scheduling definitions and instruction-table output.
- Provides a compact ABI/tooling-relevant check that crypto instructions are assigned to the expected FP-side resources and that memory forms include the extra load cost.

Visible study notes:
- All register forms use `Zn4FP0` and `Zn4FP1` only.
- All memory forms add pressure on `Zn4FP45` plus `LSU` and `Load` resources, while keeping the same steady-state throughput as register forms.
- The aggregate pressure totals line up with six register forms and six memory forms: FP0/FP1 are exercised by every instruction, while FP45 and load-side resources only appear for memory-source variants.
- `aeskeygenassist` is modeled identically to the round instructions in cost/resource terms, aside from its immediate operand spelling.

Risks:
- This test is static and won’t expose sequencing effects in a real AES round loop.
- Any future remapping of AES execution units on Zen 4, or changes in how memory forms are decomposed, will require wholesale check updates across all twelve cases.
