# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-fptoint-instructions.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-fptoint-instructions.s`
- Purpose: validates rounding-style FP-to-integer-related vector instructions for C1 Ultra.
- Configuration: `llvm-mca -instruction-tables` over `%p/../Inputs/fptoint-instructions.s`.
- Important symbols/data: covers `frint32x`, `frint32z`, `frint64x`, `frint64z` in `.2d`, `.2s`, and `.4s` forms. All are 1 uOp, latency 3, throughput 0.25; pressure lands on a subset of vector units (`V0`, `V1`, `V3`, `V4`) rather than all six.
- Dependencies/integration: checks the scheduler class for these rounding instructions and its vector resource mapping, which differs from the broader six-way distribution used by many other vector tests.
- Risks: because all variants share one profile, operand-shape-specific regressions may pass unnoticed; the partial vector-unit usage pattern is a subtle contract and easy to break if schedule classes are merged.
- Study notes: the interesting detail is not the latency but the narrower execution-unit footprint, implying LLVM models these as vector operations with less execution-port flexibility than dot/FML-style instructions.
