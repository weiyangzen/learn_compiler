# Research: sources/llvm-project/llvm/test/MC/AVR/inst-cpse.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-cpse.s`
Purpose: verifies `cpse` encoding for skip-if-equal register pairs. Integration role is control-flow-affecting compare opcode coverage, but there are no relocation checks because skip distance is implicit in execution, not encoded as an external target.
