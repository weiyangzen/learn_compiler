# Research: sources/llvm-project/llvm/test/MC/X86/apx/cmov-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cmov-intel.s`
- Purpose: Intel-syntax mirror of APX `cmov*` testing, covering the same condition matrix and 2-op/3-op operand shapes.
- Important details: It validates Intel destination-first printing and explicit memory-size rendering, again under `llvm-mc --show-encoding`. Integration role is syntax-front-end parity; main risk is operand-order confusion because Intel `cmov` here encodes the same instructions as the AT&T file but presents them differently.
