# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512ifmavl.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512ifmavl.s`
- Purpose: VL/XMM+YMM version of the IFMA regression, verifying `vpmadd52huq` and `vpmadd52luq` on narrower vectors.
- Important symbols/configuration: same harness and same variant matrix as the ZMM file, but split across XMM and YMM widths and their respective broadcast forms.
- Dependencies/integration: validates the width-sensitive scheduler behavior for Sapphire Rapids, especially that VL IFMA is modeled across `SPRPort00` and `SPRPort01` with throughput `0.50`, while load forms still consume ports 2/3/10.
- Risks: template repetition dominates; meaningful regressions are mostly numeric, so this file relies heavily on generated checks staying in sync. Broadcast forms are present, but no stores or more complex side-effect cases are covered.
- Study notes: visible difference from the ZMM file is throughput improvement (`0.50` instead of `1.00`) and symmetric port-0/1 distribution; masking and zeroing are still modeled as free in throughput/uops terms.
