# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-alu-instructions.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-alu-instructions.s`
Focused syntax-and-encoding regression for documented MIPS64 arithmetic and logical forms on little-endian `mips64r2`. It checks canonicalization of alias spellings (`and`/`or`/`xor` with immediates, omitted destination shortcuts, `dsubu`-via-negative-immediate lowering), exact encodings, complex immediate expressions, and the `.set push/.set mips32r2/.set pop` wrapper around `rdhwr`. This integrates parser sugar with printer normalization; the main risk is dependence on exact pretty-print formatting and endian byte order.
