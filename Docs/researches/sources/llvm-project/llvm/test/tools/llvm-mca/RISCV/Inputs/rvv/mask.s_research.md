# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mask.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/mask.s`
- Purpose: input set for mask-register logical ops and mask-manipulation/counting instructions.
- Important symbols/config: logical mask families include `vmand`, `vmnand`, `vmandn`, `vmxor`, `vmor`, `vmnor`, `vmorn`, `vmxnor`; structural mask ops include `vmsbf.m`, `vmsif.m`, `vmsof.m`, `vid.v`, `vcpop.m`, `vfirst.m`.
- Dependencies/integration: depends on RVV mask semantics but still uses ordinary vector register names (`v7`, `v8`, `v9`, `v16`) plus scalar destination `x8`; the file contributes non-arithmetic mask-path coverage to the test inputs.
- Risks/study notes: using general vector register syntax for mask values can obscure that these are mask operations; `vfirst.m` coverage starts at `e16` in the visible file while others include `e8`, so coverage is not uniform; count/first-set ops are useful to distinguish scalar-result instructions from mask-to-mask transforms.
