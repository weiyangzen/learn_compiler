# Research: sources/llvm-project/llvm/test/MC/VE/BC.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/BC.s`
Branch-on-condition family for VE memory-addressed branches: plain `b.*`, floating condition aliases (`baf`, `bgt`, `blt`, `bne`, `beq`, etc.), width suffixes (`l/w/d/s`), and taken/not-taken suffixes. Dependencies are operand decoding of displacement/base syntax and condition-code alias tables; role is locking down a dense alias space. Study note: many checks differ only in final opcode nybbles, so this is mainly a mnemonic-to-opcode map test.
