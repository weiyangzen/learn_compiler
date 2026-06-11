# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilo-pseudos-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilo-pseudos-invalid.s`
Negative tests for pseudo forms of `xqcilo` symbol-based accesses. It ensures incomplete pseudo invocations fail with “too few operands,” store pseudos require an explicit temp/base register where designed, and when the extension is disabled the symbol-based pseudos diagnose missing `Xqcilo` rather than silently expanding. Integration role is pseudo-parser robustness coverage. Risk: this file depends on pseudo matching happening before or after generic operand parsing in specific ways. Study note: it distinguishes memory-immediate instruction syntax from symbol-resolving pseudo syntax.
