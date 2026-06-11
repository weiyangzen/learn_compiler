# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilia-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilia-valid.s`
Positive encode/decode and compression-pattern coverage for `xqcilia`. The first half validates full-width encodings at interesting bounds; the second half under `.option noexact` proves many custom forms compress or canonicalize to standard `c.addi`, `c.andi`, `c.mv`, `c.addi16sp`, or ordinary base ISA ALU immediates when representable. Integration role is both custom encoding validation and instruction-selection fallback/compression policy. Risk: aliasing here is especially matcher-order sensitive because custom ops compete with base ISA instructions. Study note: this file is effectively a map of when large-immediate arithmetic collapses back into standard RISC-V forms.
