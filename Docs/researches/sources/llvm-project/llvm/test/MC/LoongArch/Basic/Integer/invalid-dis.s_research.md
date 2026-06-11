# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid-dis.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/invalid-dis.s`
Disassembler negative test confirming data shorter than one instruction word renders as `<unknown>`. It uses `.2byte 0x2211` and checks two unknown bytes, integrating as objdump robustness coverage for truncated instruction streams. Risk is minimal.
