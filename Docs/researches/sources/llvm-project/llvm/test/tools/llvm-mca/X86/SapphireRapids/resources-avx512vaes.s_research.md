# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vaes.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vaes.s`
- Purpose: tests Sapphire Rapids modeling of full-width VAES rounds: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`.
- Important symbols/configuration: minimal harness with just register and memory ZMM forms; checks validate instruction info plus port tables.
- Dependencies/integration: depends on the VAES scheduling description in `llvm-mca`. Execution is modeled almost entirely on `SPRPort00`; memory forms add standard load-port use on 2/3/10.
- Risks: coverage is intentionally shallow: no masked forms, no VL widths, and no store cases. This catches gross timing/model regressions but not EVEX masking behavior.
- Study notes: all four round instructions are modeled identically here: 1 uop, latency 5, throughput `1.00` for register form; memory form becomes 2 uops and latency 12.
