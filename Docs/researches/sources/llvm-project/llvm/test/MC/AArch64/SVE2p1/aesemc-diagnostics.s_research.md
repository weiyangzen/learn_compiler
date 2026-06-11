# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/aesemc-diagnostics.s`
Negative test for `aesemc`, same operand-pattern coverage as `aese-diagnostics.s` and `aesdimc-diagnostics.s`. It validates list structure, lane width/index, and matching source/destination lists.

Integration role: parser diagnostics for encrypt-round plus mix-columns form. Study note: the list-alignment rules show that register-list operands are not arbitrary ranges; they encode structure into the opcode.
