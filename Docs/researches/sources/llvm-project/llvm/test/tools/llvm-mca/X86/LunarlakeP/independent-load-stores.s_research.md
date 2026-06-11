# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/independent-load-stores.s

Source group: `group-007125-88cf5b6b9012`
Grouped report: `Docs/researches/groups/group-007125-88cf5b6b9012_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/independent-load-stores.s`
- Purpose: alias-analysis sensitivity test for Lunarlake using ten independent memory read-modify-write instructions, each `addq $44, offset(%r14)`.
- Important configuration: two `RUN` lines compare default no-alias behavior with `-noalias=false`. Both use `-timeline -timeline-max-iterations=1`, and the checks split on `NOALIAS` vs `YESALIAS`.
- Important symbols/configuration: all ten instructions are the same opcode with distinct offsets `64..640`. Each is modeled as `4` uOps, latency `12`, throughput `0.67`, and both `MayLoad` and `MayStore`.
- Dependencies/integration role: depends on `llvm-mca` memory-dependence modeling for X86 RMW instructions plus Lunarlake resource tables. It verifies that address-disjoint stores can overlap when aliasing is disabled, and that pessimistic aliasing serializes them when enabled.
- Risks: exact totals are sensitive to default alias-analysis semantics and timeline formatting. Because the test only uses one base register with constant offsets, it specifically validates offset-based independence, not broader alias reasoning.
- Study notes: the contrast is the point of the test. `NOALIAS` finishes in `681` cycles with normal overlap; `YESALIAS` explodes to `12003` cycles and the timeline shows long `=` stalls, meaning later RMWs are conservatively queued behind earlier ones despite distinct offsets.
