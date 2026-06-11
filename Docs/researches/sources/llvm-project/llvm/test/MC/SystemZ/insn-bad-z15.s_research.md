# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z15.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z15.s`
- Purpose: negative validation suite for z15/arch13 instructions and newer feature subsets, plus operand checks for new vector load/store byte-reversal families and NNP-related instructions.
- Important symbols/configuration: feature checks include `bear-enhancement`, `nnp-assist`, `processor-activity-instrumentation`, `reset-dat-protection`, `vector-packed-decimal-enhancement-2`; invalid cases cover register pairs (`dfltcc`, `kdsa`, `sortl`), displacement bounds, indexed-address prohibition for `mvcrl`, and many vector memory/immediate forms (`vlbr*`, `vler*`, `vstbr*`, `vstrs*`).
- Dependencies: z15 feature predicates, vector memory-form operand validators, register-pair logic, and consistent diagnostics.
- Integration role: prevents premature or malformed acceptance of z15-era instructions and documents operand contracts for the newest tested vector families.
- Risks: like the other `insn-bad` files, high maintenance cost and strong dependence on exact wording; mostly negative coverage, so legal boundary cases are elsewhere.
- Study notes: this file is useful for seeing how z15 expands the vector memory opcode surface while reusing the same displacement and addressing constraints seen in earlier vector families.
