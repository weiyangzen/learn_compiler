# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-fma.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-fma.s`
- Purpose: massive regression suite for Znver1 FMA-family scheduling, spanning packed/scalar, add/sub, negated forms, operand-order encodings, and memory/register sources.
- Important symbols/configuration: covers `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, `vfnmsub*`; `CHECK` tables expose width-dependent uop counts and FPU port usage.
- Dependencies/integration role: this is a central golden test for Znver1 floating-point scheduler data and for X86 mnemonic canonicalization across the FMA opcode matrix.
- Risks: file breadth makes it high-churn; any scheduler tweak for one FMA class affects hundreds of checks. It also assumes symmetric costs across many semantic variants.
- Study notes: 128-bit forms are generally 1 uop / 5-cycle latency / 0.50 throughput, 256-bit forms 2 uops / 1.00 throughput; memory forms add AGU load cost and raise latency to 12; pressure concentrates on `ZnFPU0` and `ZnFPU1`, with no ALU use.
