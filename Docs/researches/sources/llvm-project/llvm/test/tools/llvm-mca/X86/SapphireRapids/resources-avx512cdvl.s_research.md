# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512cdvl.s

Source group: `group-007138-ba7ad5473562`
Grouped report: `Docs/researches/groups/group-007138-ba7ad5473562_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512cdvl.s`
Purpose: companion llvm-mca test for the AVX-512CD VL subset on Sapphire Rapids, covering the same instruction families as the previous file but restricted to XMM/YMM forms. It verifies that the VL encodings have distinct performance/resource numbers from the full-ZMM versions.

Important symbols/configuration: it exercises `vpbroadcastmb2q`, `vpbroadcastmw2d`, `vpconflictd/q`, and `vplzcntd/q` across XMM and YMM widths, including memory broadcast, `{k1}`, and `{z}{k1}` variants. The `CHECK` tables show the intended scaling: XMM/YMM `vpconflict*` are materially cheaper than ZMM, `vplzcnt*` has 0.50 reciprocal throughput here, and the resource-pressure summary spreads work over both `SPRPort00` and `SPRPort01` in addition to load ports.

Dependencies/integration role: same toolchain dependencies as the ZMM test, but specifically validates AVX-512VL lowering/printing and the Sapphire Rapids model for narrower vector widths. It complements the full-width CD test by ensuring LLVM does not accidentally reuse ZMM cost assumptions for VL encodings.

Risks/study notes: this is still a formatting-sensitive golden test, and the large duplicated matrix means small model changes create wide diffs. Good file to compare against `resources-avx512cd.s` when studying how llvm-mca models width scaling, especially the much lower `vpconflictq` XMM cost versus YMM/ZMM.
