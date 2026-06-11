# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_support.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_support.s`
Purpose: basic archive-loading support test for Mach-O/JITLink. `ExtraDefRef` references `ExtraDef`, which is provided either via `-lExtraDef` in `-L%t` or by directly naming the archive. Integration role: archive member extraction and cross-JITDylib resolution. Risk: no value checks beyond success.
