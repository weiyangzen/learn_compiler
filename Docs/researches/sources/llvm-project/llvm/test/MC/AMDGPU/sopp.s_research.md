# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sopp.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sopp.s`
- Purpose: Baseline `SOPP` positive coverage for scalar flow-control, wait counters, message sending, VI-only GPR-index controls, and simple expression-based branch offsets.
- Important symbols/config: Tests `s_nop`, `s_endpgm`, branch-family encodings, `s_waitcnt` saturation aliases (`*_sat`), `sendmsg(...)` symbolic and raw numeric forms, `s_sendmsghalt`, and VI-only `s_set_gpr_idx_*`/`s_endpgm_saved`/`s_wakeup`.
- Dependencies: `llvm-mc`, `FileCheck`, target split between default/SI and `fiji` for VI-only ops.
- Integration role: Core control-instruction conformance suite for the MC layer, mixing encoding validation with alias canonicalization and target gating.
- Risks: Numeric `sendmsg` forms intentionally bypass some symbolic validation, so alias printer changes can affect many lines; `s_waitcnt` saturation behavior is also easy to regress.
- Study notes: The file distinguishes “accepted raw encoding” from “symbolically understood message” behavior, which matters for backwards compatibility.
