# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_debug_names_compile_unit_with_dwo_id.yaml

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/verify_debug_names_compile_unit_with_dwo_id.yaml`
Purpose: regression test that a regular `DW_TAG_compile_unit` carrying `DW_AT_GNU_dwo_id` is not misclassified as a skeleton unit. Important bits: YAML-authored DWARF v5 CU, a tiny `.debug_names` naming `"int"`, and `CHECK-NOT: error`. Dependencies/integration: `yaml2obj` plus `llvm-dwarfdump --verify`; it targets `.debug_names` verifier logic around skeleton-vs-normal unit handling. Risks/study notes: the main invariant is semantic, not structural.
