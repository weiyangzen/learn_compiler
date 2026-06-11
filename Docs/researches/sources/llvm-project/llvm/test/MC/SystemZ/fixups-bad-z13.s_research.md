# Research: sources/llvm-project/llvm/test/MC/SystemZ/fixups-bad-z13.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/fixups-bad-z13.s`
- Purpose: negative test ensuring certain z13 vector instructions reject unsupported absolute-address fixups in object emission.
- Important symbols/configuration: `not llvm-mc -triple s390x-unknown-unknown -mcpu=z13 -filetype=obj`; instructions `vleg`, `vleih`, `vleif`, `vrepi` with symbol `src`; all expect `error: Unsupported absolute address`.
- Dependencies: SystemZ fixup validation during object writing, not just parser acceptance.
- Integration role: guards relocation-layer behavior for vector immediates/address operands that cannot legally encode absolute symbolic references.
- Risks: only checks one error class; does not prove legal relocatable forms work.
- Study notes: this distinguishes parser validity from fixup legality. The assembly syntax is accepted far enough to produce a relocation decision, then rejected.
