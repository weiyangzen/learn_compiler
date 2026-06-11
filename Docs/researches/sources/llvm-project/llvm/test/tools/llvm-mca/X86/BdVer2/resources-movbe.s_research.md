# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-movbe.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-movbe.s`
- Purpose: verifies byte-swap move instruction modeling for 16/32/64-bit memory transfer forms.
- Important symbols/configuration: tests store and load variants of `movbe`. All forms are 1 uOp; stores have latency 1 and throughput 1.00, loads have latency 5 and throughput 1.50.
- Dependencies/integration role: covers endian-converting memory operations that combine load/store behavior with data manipulation.
- Risks: easy to regress if `movbe` is treated as either a plain move or a separate byte-swap sequence. Store/resource attribution must remain distinct from load forms.
- Study notes: store forms only use AGU plus `PdStore`; load forms use AGU, `PdLoad`, and both `PdEX0`/`PdEX1`, reflecting the extra byte-reordering work on load.
