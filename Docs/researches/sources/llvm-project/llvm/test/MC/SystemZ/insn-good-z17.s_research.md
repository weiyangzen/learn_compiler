# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z17.s

Source group: `group-006948-c63df0f85ff4`
Grouped report: `Docs/researches/groups/group-006948-c63df0f85ff4_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z17.s`
This is a positive `llvm-mc` encoding regression test for SystemZ `-mcpu=z17`. It verifies that newly accepted z17 mnemonics assemble and emit the exact bytes expected by the MC layer.

Key configuration is the single `RUN` pipeline: `llvm-mc -triple s390x-linux-gnu -mcpu=z17 -show-encoding | FileCheck`. The file is organized as repeated `#CHECK`/instruction pairs covering scalar GPR ops (`bdepg`, `bextg`, `cal*`, `clzg`, `ctzg`, `kimd`, `klmd`, `pfcr`), load/extract families (`lxa*`, `llxa*`), and a very large vector block with `q`-element and blend/evaluate/multiply/divide/rotate/test forms (`vavgq`, `vblend*`, `vceqq`, `vclzq`, `vcvdq`, `vd*`, `veval`, `vgem*`, `vmal*`, `vm*q`, `vr*`, `vtp`, `vtz`, `vup*`). Operand choices deliberately hit encoding boundaries: `%r0/%r15`, `%v0/%v31`, immediates `0/15/255/65535`, and signed displacements `-524288..524287`.

Dependencies are the SystemZ assembler/parser, opcode tables, operand encoders, and `FileCheck`; this file does not test semantics, only acceptance and binary encoding. Its integration role is backend ABI/tooling protection: if TableGen records, operand classes, aliasing, or CPU feature gating change, this file catches byte-level regressions quickly.

Main risks are maintenance and coverage shape. It is exhaustive on happy-path encodings but does not cover rejection paths, relocation behavior, or disassembly round-trips. Because many instructions differ only by one opcode nibble or one modifier bit, a backend bug can be visually hard to spot in review. Study note: the file is most useful as an opcode-map reference for z17 additions; the repeated edge operands make it easy to infer which nibbles encode destination/source register positions, immediate subfields, and element-width variants.
