# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-tbm.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-tbm.s`
- Purpose: verifies TBM bit-manipulation instruction modeling.
- Important coverage: `bextr` plus a large family of single-register bit-mask/bit-clear transforms (`blcfill`, `blci`, `blcic`, `blcmsk`, `blcs`, `blsfill`, `blsic`, `t1mskc`, `tzmsk`) in 32-bit and 64-bit forms.
- Visible configuration details: `bextr` is modeled as 2 uops for register sources and 3 for memory; most other TBM ops are simple 1-uop instructions with very favorable `0.33` throughput for register forms and `0.50` for memory forms. Printed names are canonicalized with width suffixes like `blcfilll`/`blcfillq`.
- Dependencies/integration: same `llvm-mca`/`FileCheck` test harness; exercises less-common X86 extension decoding and scheduling entries.
- Risks/study notes: because TBM is niche, this file is valuable as coverage against accidental removal or scheduler neglect. The canonicalized mnemonic suffixes mean printer changes can also affect expected output.
