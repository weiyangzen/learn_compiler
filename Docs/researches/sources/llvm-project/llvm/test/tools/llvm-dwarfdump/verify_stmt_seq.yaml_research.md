# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_stmt_seq.yaml

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_stmt_seq.yaml`
Purpose: verifier stress test for `DW_AT_LLVM_stmt_sequence` offsets in a hand-tampered Mach-O DWARF corpus. Important bits: multiple subprogram DIEs using both valid and invalid encodings/offsets, verbose `.debug_line` expectations, and aggregated error counts. Dependencies/integration: `yaml2obj`, `llvm-dwarfdump -verify`, and `-debug-line -verbose`; this spans line-table decoding and debug-info attribute validation. Risks/study notes: very brittle due to hard-coded offsets, duplicate-PC edge cases, and exact diagnostic text.
