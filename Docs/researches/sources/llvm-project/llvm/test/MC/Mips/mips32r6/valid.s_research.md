# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/valid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/valid.s`
Primary positive test for `mips32r6`, with emphasis on unusual r6 branch encodings, new compact branches/jumps, new FP compare/select/class instructions, coprocessor-2 eqz/nez branches, and various alias canonicalizations. Important configuration includes `-show-encoding -show-inst`, stderr warning capture for deprecated `ssnop`, and comments noting operand reordering/canonicalization for `beqc/bnec/bovc/bnvc`; it also checks `%hi/%lo` relocation syntax and selected `MCInst` names. Integration role is central r6 parser/printer/encoder coverage; risk is that this very large monolithic file mixes strict correctness with accepted canonical rewrites.
