# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_two_objects_same_name.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_two_objects_same_name.s`
Purpose: regression test for generated `__inits` symbol naming when two static archives contain object files with the same basename (`myobj.o`). Split-file content creates two archives, each with a mod-init section, then `main` calls `_myobj1` and `_myobj2`; link must succeed without init-symbol collision. Integration role: archive/object identity hygiene. Risk: relies on internal name-generation policy.
