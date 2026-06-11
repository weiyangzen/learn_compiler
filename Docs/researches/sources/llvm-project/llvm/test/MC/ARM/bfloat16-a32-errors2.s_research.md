# Research: sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors2.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors2.s`
- Purpose: malformed A32 BF16 matrix instruction tests for `vfmat.bf16` and `vfmab.bf16`.
- Important symbols/config: uses `-mattr=+v8.6a -show-encoding` and expects only failures; covers wrong register classes (`d` vs `q`), missing lane operands, extra operands, and out-of-range lane index `d0[9]`.
- Dependencies/integration: stresses operand-class validation and diagnostic candidate reporting for newly added BF16 matrix forms.
- Risks/study notes: repeated `q0, q0, q0[3]` cases intentionally probe alternative matcher branches; these tests are sensitive to matcher reordering because notes are checked verbatim.
