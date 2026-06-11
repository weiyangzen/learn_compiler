# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-dwo.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-dwo.yaml`
Purpose: tests split-DWARF failure handling when the executable references a `.dwo` file whose `.debug_info` cannot be retrieved. Important visible data is the minimal DWARF shell in the main ELF plus `DWARF.debug_str` containing `/tmp/test_dwo` and `main_split-main.dwo`, which is enough to trigger external DWO lookup logic. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is verifying that conversion falls back to symbol-table-only GSYM creation, with different user-facing warning verbosity for normal vs `--quiet` mode. Risk/study note: this fixture checks error aggregation and messaging rather than symbol fidelity, so changes to warning text or quiet-mode summarization are the main brittle points.
