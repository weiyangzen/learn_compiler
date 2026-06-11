# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp.s

Source group: `group-006901-ff3a1f982590`
Grouped report: `Docs/researches/groups/group-006901-ff3a1f982590_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vop_dpp.s`
- **Purpose:** Exhaustive DPP (Data Parallel Primitives) operand/modifier coverage across VI and GFX9, including valid encodings, unsupported generations, parser validation, and many opcode families that admit DPP forms.
- **Important symbols/configuration:** `RUN` lines target `tonga`, `gfx900`, `tahiti`, and `bonaire`; prefixes `VI`, `GFX9`, `VI9`, `GCN`, `NOSI`, `NOCI`, `NOVI`, `NOGFX9`, `NOSICI` express generation-specific support. Core DPP fields under test are `quad_perm`, `row_shl`, `row_shr`, `row_ror`, `wave_*`, `row_bcast`, `row_mask`, `bank_mask`, and `bound_ctrl`.
- **Dependencies:** Depends on exact MC encoding of DPP control words and on precise rejection of illegal immediates, SGPR operands, wide-register operands, or unsupported instruction families. Many tests also pin canonical `bound_ctrl` behavior where `0` and `1` both encode as `1`.
- **Integration role:** This is the central DPP conformance suite, spanning parser, semantic checks, opcode eligibility, and generation support. It effectively documents which VOP1/VOP2 forms gained DPP variants and which remain forbidden.
- **Risks:** Very broad and fragile. Small parser or printer changes can affect hundreds of checks, and the mix of supported/unsupported cases across VI and GFX9 makes false assumptions easy during backend cleanup.
- **Study notes:** The file teaches three separate rulesets: DPP control encoding itself, per-instruction eligibility for DPP lowering, and operand-class restrictions unique to DPP forms. The later register-size regression block shows DPP still enforces scalar-width correctness.
