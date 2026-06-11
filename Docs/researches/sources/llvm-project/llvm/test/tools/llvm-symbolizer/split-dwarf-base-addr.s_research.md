# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-base-addr.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/split-dwarf-base-addr.s`
Purpose: regression for split DWARF v5 address-base handling when symbolizing an inline call site from skeleton + DWO data. Important symbols are `main`, abstract inline `f1`, `DW_FORM_addrx` in the skeleton, `DW_FORM_rnglistx` in `.debug_rnglists.dwo`, and the shared signature tying the skeleton to the DWO CU. Dependencies are split-DWARF lookup, addr-table resolution, and inline stack emission. Integration role is ensuring symbolizer can combine base addresses with DWO ranges correctly; risk is subtle coupling between skeleton and DWO tables.
