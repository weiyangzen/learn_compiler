# Research: sources/llvm-project/llvm/test/tools/llvm-locstats/locstats-bytes-overflow.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-locstats/locstats-bytes-overflow.yaml`
Purpose: regression test for `llvm-locstats` overflow handling when computing byte-coverage statistics from pathological DWARF ranges. Important structures are ELF `.debug_loc`, `.debug_ranges`, a compile unit, and two subprograms whose `DW_AT_high_pc` is `0xffffffffffffffff`, forcing `"sum_all_variables(#bytes in parent scope)"` overflow and a tainted coverage result. Dependencies are `yaml2obj`, DWARF parsing, location-list/range-list accounting, and `FileCheck`. Integration role: validates that overflow is detected and reported as warning-plus-tainted output rather than silently wrapping or crashing. Risk/study note: this is a strong edge-case specimen for arithmetic robustness in debug-metadata analytics.
