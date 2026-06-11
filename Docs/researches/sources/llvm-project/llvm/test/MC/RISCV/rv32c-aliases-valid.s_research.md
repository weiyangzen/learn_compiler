# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32c-aliases-valid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-aliases-valid.s`
Positive compressed-alias expansion study for `li` and `addi` on rv32 with `+c`/`+zca`. It shows which immediate ranges choose `c.li`, `c.lui`, `c.addi`, `c.slli`, or full `lui/addi`, and also that `addi x2, x2, 0` canonicalizes to `c.mv sp, sp`; this is the clearest file for LLVM’s compressed alias selection heuristics.
