# Research: sources/llvm-project/llvm/test/MC/RISCV/xsmtvdot-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xsmtvdot-invalid.s`
Negative operand-constraint test for SpacemiT vector dot-product instructions. It distinguishes “NoSlide” versus “slide” forms, checks invalid register grouping/alignment, forbids destination/source overlap, and rejects certain low-numbered vector register combinations that likely violate grouping rules. Integration role is semantic validation beyond basic opcode parsing. Risk: the exact structural rules are encoded only through examples, not comments beyond overlap. Study note: this is the strongest evidence in the set that custom vector extensions reuse LLVM’s grouped-register overlap machinery.
