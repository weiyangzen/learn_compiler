# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-branch-instructions.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-branch-instructions.s`
- Purpose: encoding test for common microMIPS branch instructions in both endian modes.
- Key config: microMIPS only; checks inserted nops after delay-slot branches.
- Important symbols: `b`, `beq`, `bgez`, `bgezal`, `bltzal`, `bgtz`, `blez`, `bne`, `bal`, `bgezals`, `bltzals`.
- Integration role: baseline encoding coverage for branch/control-flow opcode forms.
- Risks/study notes: branch-likely-style `...als` forms differ in trailing nop width from some other branches.
