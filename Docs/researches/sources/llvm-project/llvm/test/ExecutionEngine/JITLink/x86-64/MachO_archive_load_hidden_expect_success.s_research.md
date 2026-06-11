# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_success.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_success.s`
Purpose: success counterpart where hidden loading is done into the same linkage context, so `ExtraDefRef` may resolve `ExtraDef`. It tests both `-hidden-lExtraDef` and `-load_hidden libExtraDef.a`. Integration role: verifies object-interface rewriting for hidden archive loads without breaking intra-JITDylib use. Study note: same source as failure case, but different load topology.
