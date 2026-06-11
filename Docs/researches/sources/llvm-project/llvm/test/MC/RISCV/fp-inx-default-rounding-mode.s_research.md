# Research: sources/llvm-project/llvm/test/MC/RISCV/fp-inx-default-rounding-mode.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fp-inx-default-rounding-mode.s`
- Purpose: same default-rounding-mode coverage as above, but for the integer-register FP extensions `Zfinx`/`Zdinx`/`Zhinx`.
- Important symbols/config: identical structure to the FP-register test, but operands are GPRs (`a0`, `a1`, etc.) and features are `+zdinx,+zhinx`.
- Dependencies/integration: validates that INX-family instruction aliases and printer behavior mirror the classic FP-register families.
- Risks/study notes: good comparative study file because it shows semantic parity between `f`/`d`/`h` style instructions and their integer-register encodings at the MC surface.
