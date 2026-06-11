# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/fat-macho-symtab-file.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/fat-macho-symtab-file.yaml`
Purpose: validates `--symtab-file` across thin and fat Mach-O combinations, including success paths and error handling when architecture selection is ambiguous or absent. Important fixtures are split-file generated `armv7-symtab.yaml` and `arm64-symtab.yaml`; the arm64 symtab intentionally has two function symbols (`_main`, `_helper`) so the test can prove the external symtab slice was used instead of the debug file’s own symbols. It depends on `yaml2obj`, `llvm-lipo`, `llvm-gsymutil`, and `FileCheck`, and integrates the external symtab matching logic for fat/thin debug inputs. Risks/study notes: most assertions target architecture resolution rules, especially “fat debug + thin symtab requires `--arch`” and “missing target arch in symtab fat file must fail clearly.”
