# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st2h.s`
Positive coverage for `st2h` register-offset and VL-scaled immediate forms, with exact bytes and canonical disassembly. The file’s integration role is straightforward MC regression for paired halfword stores under both SVE and SME, with `-mattr=-sve` checks ensuring undecodable opcodes print as `<unknown>`.
