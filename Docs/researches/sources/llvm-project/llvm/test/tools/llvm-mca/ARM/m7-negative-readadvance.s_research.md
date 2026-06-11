# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m7-negative-readadvance.s

Source group: `group-007063-50375374cba4`
Grouped report: `Docs/researches/groups/group-007063-50375374cba4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m7-negative-readadvance.s`
Purpose: targeted timeline test for negative read-advance handling on Cortex-M7. It models two dependent `add` instructions feeding a `vldr`, with explicit `# ReadAdvance:` annotations meant to influence dependency timing, then checks the one-iteration timeline output.

Important configuration/symbols: `RUN:` uses `-mtriple=arm -mcpu=cortex-m7 --timeline --iterations=1`, so this is not an instruction-table sweep but a dependency/timeline test. The key visible metadata is `# ReadAdvance: 0` before the second `add` and `# ReadAdvance: -1` before `vldr d0, [r1]`. The `CHECK` section asserts totals, resource pressure, and the compact timeline (`DE`, `DeE`).

Dependencies/integration role: depends on `llvm-mca` parsing `ReadAdvance` comments in the test format and applying them to operand readiness. It validates that a negative read advance does not incorrectly delay the dependent `vldr`; the load still dispatches/execut es within the checked 6-cycle block.

Risks: this is semantically narrow and easy to break with timeline-format changes or dependency-model adjustments. Because it uses exact character-level timeline output, even harmless presentation changes would fail it. Study notes: both `add.w` ops are single-cycle ALU ops on opposite ALU slots in the pressure table, while `vldr d0, [r1]` consumes both load halves plus both VPort halves.
