# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-control-instructions.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-control-instructions.s`
- Purpose: encoding and MCInst-name coverage for microMIPS control/system instructions.
- Key config: uses `-show-inst` to verify mnemonic-to-MCInst mapping as well as bytes.
- Important symbols: `sdbbp`, `rdhwr`, `cache/pref`, `ssnop/ehb/pause`, `break`, `syscall`, `eret/deret`, `di/ei`, `wait`, TLB ops, `prefx`.
- Integration role: validates privileged/control opcode encodings and internal instruction selection.
- Risks/study notes: comments explicitly ensure no synthetic `.set push/pop` noise appears around `rdhwr`; immediate-bearing `break/syscall/wait` forms are included.
