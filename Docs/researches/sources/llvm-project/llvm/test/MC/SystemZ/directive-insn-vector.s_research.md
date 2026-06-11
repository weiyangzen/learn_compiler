# Research: sources/llvm-project/llvm/test/MC/SystemZ/directive-insn-vector.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/directive-insn-vector.s`
- Purpose: tests `.insn` directive support for SystemZ vector instruction formats and confirms that raw encoded directives disassemble back to expected vector mnemonics.
- Important symbols/configuration: object-generation pipeline `llvm-mc ... -filetype=obj | llvm-objdump --mcpu=z14 -d`; covers `.insn` formats `vrv`, `vri`, `vrx`, `vrs`, `vrr`, `vsi`; examples include `vgef`, `vftci`, `vl`, `vlgvb/vlgvg`, `vlr`, `wfchdbs`, `vlrl`.
- Dependencies: `.insn` parser, format-specific operand packing, vector register parsing, and disassembler correctness for z14.
- Integration role: regression coverage for “escape hatch” assembly authoring via `.insn`, important for bring-up or unsupported mnemonic cases.
- Risks: only positive examples; format coverage is partial; reliance on objdump output ties test behavior to disassembler canonicalization.
- Study notes: compare the format tag (`vrr`, `vrx`, etc.) with operand order to understand the encoding template each directive expects.
