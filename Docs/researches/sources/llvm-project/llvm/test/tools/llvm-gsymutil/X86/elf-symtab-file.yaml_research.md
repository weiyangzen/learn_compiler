# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-symtab-file.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-symtab-file.yaml`
Purpose: ELF-side coverage for `--symtab-file`, combining a debug-only executable with a symbol-only executable, then validating architecture mismatch and invalid-file errors. Important fixtures are `debug.yaml` with DWARF but empty `Symbols`, `symtab.yaml` with `main` and `_start` but no DWARF, and `aarch64-symtab.yaml` as the intentional arch mismatch. Dependencies are `split-file`, `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is the alternate symbol-source path for ELF, mirroring the Mach-O test family. Risk/study note: the debug fixture’s DWARF is intentionally tiny, so the main behavior under test is object-file validation and arch compatibility, not complex function merging.
