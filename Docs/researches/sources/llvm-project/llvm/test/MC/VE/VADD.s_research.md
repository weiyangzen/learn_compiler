# Research: sources/llvm-project/llvm/test/MC/VE/VADD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VADD.s`
Vector unsigned add family with scalar-to-vector, vector special `%vix`, partial-vector aliases (`pvaddu.lo/up`), and optional `%vm` masking. Dependencies are vector operand parser, mask handling, and alias canonicalization. Role is a core vector arithmetic opcode/alias test. Study note: low/high-part (`lo/up`) and masked full-width forms are a recurring VE vector pattern.
