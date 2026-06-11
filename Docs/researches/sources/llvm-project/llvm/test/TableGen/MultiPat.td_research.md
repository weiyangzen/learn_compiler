# Research: sources/llvm-project/llvm/test/TableGen/MultiPat.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MultiPat.td`
Purpose: complex pattern-generation test using nested `!foreach`/`!subst` across multiclass-instantiated instructions. Important symbols are vector value types, intrinsics, `Pattern`/`Pat`, `Inst`, `Base`, multiclass `arith`, and `defm ADD`; dependency is raw TableGen pattern expression evaluation. Integration role: verifies substitution of placeholder records (`REGCLASS`, `INTRINSIC`, `MNEMONIC`) into both instruction patterns and result patterns for PS/PD variants. Risk/study note: dense example of meta-programming in `.td` files.
