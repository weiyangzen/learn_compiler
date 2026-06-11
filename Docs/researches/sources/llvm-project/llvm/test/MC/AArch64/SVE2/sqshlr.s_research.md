# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlr.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqshlr.s`
Positive regression for `sqshlr` predicated destructive register-shift forms with standard bytes/feature/objdump checks. It anchors the opcode-specific disassembly while sharing the same operand contract as `sqshl`’s register form.
