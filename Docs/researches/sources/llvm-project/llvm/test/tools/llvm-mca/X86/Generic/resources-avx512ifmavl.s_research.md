# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512ifmavl.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512ifmavl.s`
Purpose: same IFMA validation as above, but for AVX-512VL XMM/YMM encodings. Important coverage includes `vpmadd52huq`/`vpmadd52luq`, register and memory forms, lane-broadcasts (`{1to2}` for XMM, `{1to4}` for YMM), and `{%k1}` / `{%k1} {z}` variants. Dependencies and integration are the same `llvm-mca` plus `FileCheck` pipeline, but this file specifically guards the VL scheduler entries rather than ZMM-only ones. Risks: the file duplicates many near-identical checks, so copy/paste drift is possible; exact numbers make it sensitive to scheduler-table churn. Study notes: XMM memory forms are modeled one cycle lower latency than YMM memory forms (11 vs 12), while all reg-reg variants stay at 1 uOp, 5 cycles, throughput 1.00, with work concentrated on `SBPort0` and loads on `SBPort23`.
