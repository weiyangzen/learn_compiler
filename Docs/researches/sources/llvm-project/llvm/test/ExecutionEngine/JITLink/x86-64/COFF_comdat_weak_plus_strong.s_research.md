# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_plus_strong.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_plus_strong.s`
Purpose: intended failure test for weak COMDAT plus strong ordinary definition, currently `XFAIL`. Inputs combine `COFF_comdat_weak_def.yaml` and `COFF_strong_def.yaml`; expected behavior is duplicate-definition rejection, but the comment says current behavior is incomplete. Integration role: documents a known gap in COFF duplicate handling. Study note: the checked graph only demonstrates the strong section being present.
