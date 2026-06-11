# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/zero-idioms.s

Source group: `group-007162-2e1d9979984e`
Grouped report: `Docs/researches/groups/group-007162-2e1d9979984e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/zero-idioms.s`
Purpose: validates Znver2 `llvm-mca` handling of zero-idiom and self-canceling patterns, especially that they consume no physical register mappings while still carrying modeled latency/uop/resource data. It also checks timeline and register-file statistics, not just instruction tables.

Important configuration and symbols:
- `RUN: llvm-mca ... -timeline -register-file-stats -iterations=1`
- Covers scalar zeroing (`sub reg,reg`, `xor reg,reg`), SIMD compare/subtract self-idioms, `andn`/`pandn`, and XOR-family idioms across MMX/XMM/YMM and VEX forms.
- Assertions include:
  - overall block stats (`Instructions: 83`, `Total Cycles: 27`, `Total uOps: 83`, `Block RThroughput: 20.8`)
  - per-instruction scheduling
  - register file stats showing `Total number of mappings created: 0` for both `Zn2FpuPRF` and `Zn2IntegerPRF`
  - detailed timeline and wait-time tables.

Dependencies and integration role:
- Depends on `llvm-mca` zero-idiom recognition logic plus Znver2 scheduler/register-file models.
- This is more than a scheduler test: it checks rename/elimination behavior exposed through `register-file-stats` and the timeline view.

Visible model behavior worth noting:
- All instructions remain `1` uop with low latency, but the key validated property is zero PRF mappings, meaning the model treats them as dependency-breaking/eliminated idioms at rename/register-allocation level.
- Resource pressure still exists even when mappings are zero, so this test distinguishes rename elimination from “free execution.”
- Width and opcode family matter in the timeline: wider vector forms show longer queue waits even though mappings stay at zero.
- Self-destination and separate-destination VEX forms are both covered, so the test checks idiom recognition beyond exact same-register destination in every case.

Risks and study notes:
- This file is sensitive to subtle `llvm-mca` modeling changes: a backend tweak can affect instruction tables, PRF counts, timeline rendering, and wait-time summaries simultaneously.
- The test demonstrates that “zero idiom” in `llvm-mca` is a rename/register-file property, not an absence of execution-resource accounting.
- Best file in this set for studying LLVM’s distinction between scheduler cost, resource pressure, and physical-register allocation effects.
