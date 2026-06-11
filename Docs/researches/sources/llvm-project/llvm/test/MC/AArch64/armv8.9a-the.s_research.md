# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-the.s`
Broad FEAT_THE regression: sysregs `RCWMASK_EL1`/`RCWSMASK_EL1` and a large matrix of `rcw*`/`rcws*` CAS, CLR, SET, SWP, and paired `...p` forms, with separate `+d128` requirements for pair-width operations. The RUN lines verify feature/version gating, object/disassembly symmetry, raw `<unknown>` fallback, and missing-`d128` errors; main risk is subtle interaction between feature predicates and operand restrictions on paired forms.
