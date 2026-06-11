# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_duplicate_file_warning.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_duplicate_file_warning.yaml`
Purpose: line-table verifier warning test for duplicate file entries in the prologue. Key data is a single CU pointing to a v2 `.debug_line` whose `Files:` list repeats `main.c` with identical directory/time/length metadata; integration is warning-only validation of prologue canonicalization, and the risk is distinguishing benign duplication warnings from hard errors.
