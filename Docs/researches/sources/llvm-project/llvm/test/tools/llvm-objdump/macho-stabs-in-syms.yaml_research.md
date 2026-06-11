# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/macho-stabs-in-syms.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/macho-stabs-in-syms.yaml`
Purpose: checks `--syms` survives Mach-O stabs entries whose `n_sect` is out of normal range, since stabs repurpose fields. Important structure is the first `NameList` entry with `n_type: 0x64` and `n_sect: 42`. Integration role is robust symbol-table printing for Mach-O debug symbols; risk is crash/validation regressions.
