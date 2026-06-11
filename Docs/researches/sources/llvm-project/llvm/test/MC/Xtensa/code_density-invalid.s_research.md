# Research: sources/llvm-project/llvm/test/MC/Xtensa/code_density-invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/code_density-invalid.s`
This negative suite for `+density` validates the constrained immediate/offset domains of compressed instructions like `addi.n`, `movi.n`, and `l32i.n`. Integration role: compressed-encoding operand validation. Risk is that compressed instructions often have encoded-immediate holes (for example, “except 0”), so a generic range check is not enough; this file ensures those holes stay enforced.
