# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_attr_file_indexes_no_files.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_attr_file_indexes_no_files.yaml`
Purpose: same verifier path as the previous test, but with an empty file table so diagnostics should mention that the prologue file table is empty. Dependencies are the same YAML-generated DWARF components except `.debug_line` has directories but no `Files:` array; study note: this separates “bad index in nonempty table” from “bad index when no files exist,” which often diverge in verifier code.
