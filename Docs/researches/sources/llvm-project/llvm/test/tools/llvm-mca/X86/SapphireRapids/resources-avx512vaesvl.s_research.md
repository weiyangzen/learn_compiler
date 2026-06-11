# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vaesvl.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vaesvl.s`
- Purpose: VL/XMM+YMM version of the VAES regression.
- Important symbols/configuration: enumerates the same four VAES round instructions for XMM and YMM register/memory forms under the standard `llvm-mca` + `FileCheck` harness.
- Dependencies/integration: verifies that Sapphire Rapids models narrower VAES ops with throughput `0.50` and balanced `SPRPort00`/`SPRPort01` usage; memory forms additionally touch ports 2/3/10.
- Risks: like the ZMM file, this intentionally omits masking and zeroing coverage. Because all rows are numerically identical across instruction names and widths, copy/paste mistakes would be hard to spot without regeneration.
- Study notes: the key distinction from full-width VAES is width-scaled throughput, not latency; all round variants stay uniform.
