# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512ifmavl.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512ifmavl.s`
Purpose: VL-width version of the IFMA scheduling test for XMM/YMM forms on Ice Lake Server.
Important symbols/configuration: Tests `vpmadd52huq` and `vpmadd52luq` across XMM and YMM widths with mask/zero-mask and broadcast-memory variants (`{1to2}` / `{1to4}`). Register forms remain `1` uOp, `5` cycle latency, `0.50` throughput; memory latency is `11` cycles for XMM and `12` for YMM.
Dependencies/integration: Same `llvm-mca` + `FileCheck` harness, but specifically guards the VL encodings/scheduler entries.
Risks: Because XMM/YMM expectations are nearly identical aside from memory latency and broadcast factor, width-specific regressions can be subtle. As with the ZMM test, identical assertions for `huq` and `luq` reduce differentiation.
Study notes: Aggregate pressure lands only on ports 0/1 plus load ports 2/3, matching the GFNI-VL style of “same execution shape, width-adjusted latency.”
