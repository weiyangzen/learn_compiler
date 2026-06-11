# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop2-fake16.s

Source group: `group-006833-8cc68444af21`
Grouped report: `Docs/researches/groups/group-006833-8cc68444af21_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop2-fake16.s`

Purpose: MC test for GFX12 VOP2-derived instructions assembled as VOP3 `e64`, with special focus on fake16 mode, wave32 vs wave64 operand legality, and canonicalization of aliases. It mixes positive encoding checks with negative diagnostic checks.

Important symbols/configuration:
- `RUN:` uses `not llvm-mc` with `-real-true16` disabled and both `+wavefrontsize32` and `+wavefrontsize64`.
- Two modes are checked:
  - `-show-encoding` with `W32`/`W64` prefixes for successful encodings.
  - `-filetype=null` stderr with `W32-ERR`/`W64-ERR` for expected operand errors.
- Wave-size-sensitive carry/condition operands are the main configuration dimension:
  - Wave32 accepts single SGPR condition/carry operands like `s6`, `s3`, `vcc_lo`, `exec_hi`.
  - Wave64 expects SGPR pairs like `s[12:13]`, `s[6:7]`, `vcc`, `exec`, `ttmp[14:15]`.
- The file covers many VOP2 families promoted to VOP3: arithmetic, min/max, logic, shifts, packed converts, FMAC, ldexp, carry/borrow forms, and conditionals.
- It also checks canonical alias printing:
  - `v_cvt_pkrtz_f16_f32_e64` prints as `v_cvt_pk_rtz_f16_f32_e64`.
  - `v_mul_legacy_f32_e64` prints as `v_mul_dx9_zero_f32_e64`.

Dependencies:
- LLVM AMDGPU MC operand validator, wavefront-size-specific register class rules, immediate/literal encoding, VOP3 modifier handling, and `FileCheck`.
- Uses line-relative diagnostic matching (`[[@LINE-1]]`, `[[@LINE-2]]`) to pin exact parser failure locations.

Integration role:
- Guards the assembler’s compatibility layer where older/fake16 VOP2 spellings are accepted as VOP3 encodings on GFX12.
- Validates that special scalar-like operands (`src_scc`, `vcc_lo/hi`, `exec_lo/hi`, `m0`, `null`, literals) are accepted or rejected in the right mode.
- Confirms printer normalization so downstream tests and tools see one canonical spelling.

Risks:
- Like the first file, this is parser/encoder coverage only; it does not validate execution semantics.
- Diagnostic tests are sensitive to wording and column changes, so refactors in operand parsing can cause wide churn.
- Because many cases are repetitive, a systemic bug in operand-class tables may still require only a few lines to detect, but manual review is harder.

Study notes:
- The file is structured as paired wave32/wave64 legality checks around the same instruction forms; that is the core behavior under test.
- Literal constants demonstrate 8-byte vs 12-byte encodings depending on inline immediates.
- VOP3 modifiers (`clamp`, `mul`, `div`, neg/abs) are intentionally combined with fake16/VOP2-origin instructions to ensure the promoted form still obeys VOP3 modifier rules.
- `v_add_co_ci_u32_e64`, `v_sub*_co_ci_u32_e64`, and `v_cndmask_b32_e64` are the clearest examples of wavefront-dependent operand validation.
