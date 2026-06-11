# Research: sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names-d.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/numeric-reg-names-d.s`
Floating-point register pretty-printer test under `-M numeric` with `+f,+d`. It walks every ABI alias family and confirms assembly/disassembly normalize to `f0`-`f31` via repeated `fsqrt.d`, so its integration role is register-name rendering, not execution semantics.
