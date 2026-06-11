# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pltdbl.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pltdbl.s`
Purpose: instruction-form PLT DBL relocations on z16 for 16/12/24-bit branch encodings. `test_plt16dbl`, `test_plt12dbl`, and `test_plt24dbl` branch to `external_addr*@plt`, and checks read the scaled displacement fields against stub deltas. Integration role: verifies SystemZ z16 branch formats plus PLT stub selection. Risk: tightly tied to z16-specific encodings.
