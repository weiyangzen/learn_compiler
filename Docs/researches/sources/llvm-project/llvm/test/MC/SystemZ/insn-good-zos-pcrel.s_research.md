# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-zos-pcrel.s

Source group: `group-006948-c63df0f85ff4`
Grouped report: `Docs/researches/groups/group-006948-c63df0f85ff4_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-zos-pcrel.s`
This is a z/OS-specific PC-relative alias test, not a general Linux/SystemZ encoding file. It verifies that GNU-as-on-z/OS syntax and mnemonic alias normalization produce the expected canonical instruction names and PC-relative fixups.

The key configuration is `-triple s390x-ibm-zos -emit-gnuas-syntax-on-zos=1 --output-asm-variant=0`. The file uses `*` comments and checks that source aliases like `jlnop`, `jle`, `jlne`, `jlh`, `jlnh`, `jll`, `jlnl`, `jlz`, `jlnz`, `jlp`, `jlnp`, `jlm`, `jlnm`, and `jlu` are emitted or normalized to canonical `jg*`/`br*l` forms with `FK_390_PC32DBL` fixups against `FOO`.

Dependencies are the z/OS syntax mode in the assembler frontend, alias tables for conditional branch mnemonics, and PC-relative relocation printing. Integration role is narrow but important: it protects the platform-specific text interface, ensuring users of z/OS-flavored assembly get stable parsing and printed encodings even when aliases differ from the generic SystemZ spelling.

The main risk is alias drift. Because the file checks textual normalization as well as bytes, a harmless printer change could fail it, while missing broader z/OS syntax cases elsewhere. It also only covers one relocation kind and one instruction family. Study note: this file is best read as an alias map between z/OS branch mnemonics and the canonical `brcl`/`jg*` encodings rather than as an opcode inventory.
