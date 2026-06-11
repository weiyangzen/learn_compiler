# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx942_err_pos.s

Source group: `group-006886-4f3cd11fd65a`
Grouped report: `Docs/researches/groups/group-006886-4f3cd11fd65a_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx942_err_pos.s`
- Purpose: column-accurate diagnostic-position test for one specific gfx942 rule: some instructions must not use `sc0`.
- Important configuration: `FileCheck --strict-whitespace` verifies not just the message but the echoed source line and caret position.
- Important symbols: two `global_atomic_or` examples with different modifier orderings, both expected to emit `error: instruction must not use sc0`.
- Dependencies: MC diagnostic source-location reporting and stable pretty-printing of the input line.
- Integration role: guards UX-quality behavior, ensuring assembler errors point at the offending modifier regardless of operand ordering.
- Risks: brittle by design; any formatting or caret-placement change breaks it even if semantic validation remains correct.
- Study notes: this is a targeted diagnostic regression test, not opcode coverage. It exists to lock down where the parser anchors the error.
