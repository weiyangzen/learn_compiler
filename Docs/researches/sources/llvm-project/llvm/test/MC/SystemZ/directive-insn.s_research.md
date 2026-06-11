# Research: sources/llvm-project/llvm/test/MC/SystemZ/directive-insn.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/directive-insn.s`
- Purpose: broad `.insn` directive coverage for many scalar SystemZ instruction formats, including PC-relative immediates, GR/FP mixes, and memory forms.
- Important symbols/configuration: same `llvm-mc | llvm-objdump` structure; formats include `e`, `ri`, `rie`, `ril`, `rilu`, `ris`, `rr`, `rre`, `rrf`, `rrs`, `rs`, `rsi`, `rse`, `rsy`, `rx`, `rxe`, `rxf`, `rxy`, `s`, `si`, `siy`, `sil`, `ss`, `sse`, `ssf`; comments note GAS-compatible PC-relative interpretation for several immediates.
- Dependencies: `.insn` directive dispatcher, per-format operand validation, label resolution, and disassembler canonical output.
- Integration role: central low-level conformance test for direct encoding support, which is important when users need opcodes before mnemonic support or want exact format control.
- Risks: easy to break with disassembler spelling changes; format names are only tested with representative instructions, not exhaustive edge cases.
- Study notes: the comments about GAS are significant: LLVM intentionally mirrors GNU assembler semantics for some immediate fields that are treated as PC-relative.
