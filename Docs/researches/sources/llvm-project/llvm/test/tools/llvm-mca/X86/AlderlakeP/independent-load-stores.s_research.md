# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/independent-load-stores.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/independent-load-stores.s`
- Purpose: compares `llvm-mca` behavior for independent memory RMWs with and without alias analysis on Alder Lake P.
- Important symbols/config: two `RUN` lines, one default and one `-noalias=false`; `FileCheck` prefixes split expectations into `NOALIAS` and `YESALIAS`.
- Dependencies: x86 Alder Lake scheduling model, `llvm-mca` timeline view, alias-analysis option handling.
- Integration role: verifies that disjoint addresses can overlap aggressively when aliasing is disabled, but serialize when aliasing is conservatively enabled.
- Risks: address independence is encoded only by offsets; if alias logic or memory-dependence modeling changes, the enormous cycle delta will shift.
- Study notes: same 10 `addq $44, offset(%r14)` instructions take `1014` cycles with default no-alias behavior versus `12003` with aliasing forced on. The timeline and average wait times are the core assertions, not just instruction tables.
