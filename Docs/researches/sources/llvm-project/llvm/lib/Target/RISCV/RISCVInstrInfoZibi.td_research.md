# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZibi.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZibi.td`
- Purpose: defines `Zibi` “branch with immediate” integer branches.
- Important symbols/configuration: custom immediate `imm5_zibi` encoding 1..31 and `-1` via zero codepoint; `Branch_imm` template; instructions `BEQI`, `BNEI`; long-branch pseudos; select/branch patterns via `BccImmPat` and `SelectZibi`.
- Dependencies: uses `RVInstBIMM`, generic long-branch pseudo infrastructure, `riscv_brcc`, and selectcc lowering helpers.
- Integration role: exposes compare-against-small-immediate branches/selects directly in ISel and branch relaxation.
- Risks: the `-1` special encoding is non-obvious and parser/encoder/decoder must stay consistent. Only EQ/NE are supported here.
- Study notes: very compact file; most of its significance is the nonstandard immediate domain.
