# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-names-local-tu-bad-tu-index.yaml

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-names-local-tu-bad-tu-index.yaml`
Purpose: negative `llvm-dwarfdump -verify` test for `.debug_names` local type-unit validation. Important bits: hand-authored ELF YAML, one `.debug_names` entry with a bad `DW_IDX_type_unit` reference, and `CHECK` lines asserting the exact verifier diagnostics. Dependencies/integration: `yaml2obj`, `llvm-dwarfdump`, and `FileCheck`; it exercises the verifier path that maps name-index entries back to local TUs. Risks/study notes: mostly raw section bytes, so any layout or wording change in verifier output is brittle.
