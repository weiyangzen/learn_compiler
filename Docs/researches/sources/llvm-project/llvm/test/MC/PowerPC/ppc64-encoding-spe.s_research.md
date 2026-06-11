# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-spe.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-spe.s`
- Purpose: very large encoding regression for the Signal Processing Engine extension on PPC64.
- Important symbols/config: uses `%rN` and `%crN` register syntax, covers indexed and displacement memory forms, immediate forms, compare instructions producing CR fields, integer/vector-style SPE ops, and SPE floating-point instructions (`efd*`, `efs*`).
- Coverage includes load/store splat variants, merge/select/bitwise ops, saturating and multiply-accumulate families, shift/rotate/splat instructions, and a second large block of SPE scalar floating-point convert/compare/arithmetic operations.
- Dependencies/integration: exercises assembler parsing for SPE-specific mnemonics, alternate operand forms, CR operands, displacement scaling rules, and endian-correct emission.
- Risks: this file is highly manual and extremely dense; it is good at catching regressions but hard to audit for accidental gaps or duplicated expectations. It also assumes the backend continues to accept `%r`-prefixed syntax for this extension.
- Study notes: the file is useful as an opcode catalog. The first half emphasizes SPE integer/DSP semantics; the later `efd*` / `efs*` block shows the extension’s separate FP encoding space.
