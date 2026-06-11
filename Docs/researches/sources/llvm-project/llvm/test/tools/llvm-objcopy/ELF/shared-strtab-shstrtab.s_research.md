# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/shared-strtab-shstrtab.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/shared-strtab-shstrtab.s`
- Purpose: ELF regression test proving `llvm-objcopy` preserves a single shared string table used for both section names and symbol names, instead of materializing a separate `.shstrtab`. It assembles one `.foo` section and one absolute symbol `foo = 0x4321`, then exercises copy, section/symbol rename, section/symbol removal, section/symbol addition, and `--strip-all`.
- Dependencies/integration/risk/study notes: Depends on `llvm-mc`, `llvm-objcopy`, `llvm-readobj`, and `FileCheck`; the `--implicit-check-not=.shstrtab` assertions are the key ABI-level invariant. Good study point for objcopy pass ordering and shared-name-table mutation bugs, especially when names are inserted or deleted.
