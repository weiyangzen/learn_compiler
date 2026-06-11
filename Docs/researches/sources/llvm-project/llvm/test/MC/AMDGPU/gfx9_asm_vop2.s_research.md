# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s/chunk-d2a9225f35d6-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s/chunk-d2a9225f35d6-00002-of-00003_research.md` |
| 3 | 524288-602952 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s/chunk-d2a9225f35d6-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d2a9225f35d6-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`

**Purpose:** LLVM MC regression test for AMDGPU `gfx900` VOP2 assembly encoding. The visible chunk feeds assembly to `llvm-mc` and checks exact emitted instruction bytes with `FileCheck`.

**Configuration:** The test command is:

```
// RUN: llvm-mc -triple=amdgcn -mcpu=gfx900 -show-encoding %s | FileCheck %s
```

This makes the file a binary-encoding contract for the AMDGCN assembler, not a runtime program.

**Important coverage:** The chunk tests many VOP2 mnemonics and operand forms, including `v_cndmask_b32`, `v_add_f32`, `v_sub_f32`, `v_subrev_f32`, `v_mul_*`, min/max variants, shifts, bitwise ops, carry/borrow forms, f16/u16/i16 variants, `v_madmk_*`, and `v_madak_*`. It also covers SDWA and DPP suffixed encodings such as `_sdwa` and `_dpp`.

**Operand/encoding cases:** The test systematically varies destination/source registers (`v5`, `v255`, `v1`, `v2`, `s1`, `s101`) and special registers/sources such as `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`, `ttmp15`, `m0`, `exec_lo`, `exec_hi`, `src_vccz`, `src_execz`, `src_scc`, and `src_lds_direct`. It also validates inline constants and literal constants, including integer, floating, 16-bit, and 32-bit immediates. Literal encodings are checked in little-endian byte order.

**SDWA/DPP details:** SDWA tests cover `dst_sel`, `dst_unused`, `src0_sel`, `src1_sel`, `clamp`, `mul`, `div`, source modifiers like `-v1`, `|v1|`, and `sext(v1)`. DPP tests cover `quad_perm`, `row_mirror`, `row_half_mirror`, `row_bcast`, `wave_*`, `row_*`, `row_mask`, `bank_mask`, and `bound_ctrl`.

**Dependencies/integration role:** This file depends on LLVM’s lit/FileCheck test infrastructure, `llvm-mc`, and AMDGPU target encoding support. It integrates as an MC-layer assembler encoding regression test under `llvm/test/MC/AMDGPU`.

**Risks:** The checks are intentionally brittle: any legitimate encoding change, operand parser change, default modifier change, or register-numbering adjustment requires updating many exact byte arrays. Because this is a partial chunk ending mid-test, later coverage and any negative/error tests are not visible here.

**Study notes:** Read this as a table of assembler surface syntax to machine encoding. The repeated patterns make it useful for learning AMDGPU operand encoding classes, literal handling, and how SDWA/DPP modifier bits are packed.

### Chunk 2: `chunk-d2a9225f35d6-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`

Partial chunk of an LLVM MC AMDGPU `gfx9` assembler encoding test. It is a dense table of VOP2 instruction forms with `// CHECK:` byte sequences, validating exact machine-code encodings for SDWA and DPP variants.

Purpose: verify assembler parsing and encoding for many VOP2 opcodes, especially operand encoding, SDWA selectors, DPP controls, clamp/neg/abs modifiers, and carry-out forms.

Important visible instruction families include:
- 32-bit integer/logical: `v_ashrrev_i32`, `v_lshlrev_b32`, `v_and_b32`, `v_or_b32`, `v_xor_b32`
- carry arithmetic: `v_add_co_u32`, `v_sub_co_u32`, `v_subrev_co_u32`, `v_addc_co_u32`, `v_subb_co_u32`, `v_subbrev_co_u32`
- 16-bit float/int: `v_add_f16`, `v_sub_f16`, `v_subrev_f16`, `v_mul_f16`, `v_mac_f16`, `v_min_f16`, `v_max_f16`, `v_add_u16`, `v_sub_u16`, `v_subrev_u16`, `v_mul_lo_u16`, shifts
- DPP-only MAC forms: `v_mac_f32_dpp`, `v_mac_f16_dpp`

Key encoding patterns:
- SDWA forms use leading byte `0xf9`; DPP forms use `0xfa`.
- Opcode bytes progress by instruction family, e.g. visible bases include `0x22`, `0x24`, `0x26`, through `0x5e`.
- High register values are explicitly tested with `v255`.
- Scalar and special source operands are encoded: `s1`, `s101`, `flat_scratch_lo/hi`, `vcc_lo/hi`, `ttmp15`, `m0`, `exec_lo/hi`.
- Literal/special source constants are tested where valid: `0`, `-1`, `0.5`, `-4.0`, `src_vccz`, `src_execz`, `src_scc`.
- Carry instructions include explicit `vcc` destination/source carry operands.

Important SDWA configuration:
- `dst_sel`: `BYTE_0..BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`
- `dst_unused`: `UNUSED_PAD`, `UNUSED_SEXT`, `UNUSED_PRESERVE`
- `src0_sel` / `src1_sel`: byte/word/dword selectors
- `sext(vN)` maps to selector byte `0x0e`.
- Omitted `dst_sel` with `dst_unused:UNUSED_PAD` behaves like `DWORD`; omitted `dst_unused` with `dst_sel:DWORD` visibly encodes as `UNUSED_PRESERVE`.
- Floating-point SDWA forms test `-vN` and `|vN|`, reflected in source selector modifier bytes such as `0x16` and `0x26`.
- `clamp` is tested on arithmetic/floating forms and changes the SDWA control byte from `0x06` to `0x26`.

Important DPP configuration:
- `quad_perm:[0,1,2,3]` encodes as `0xe4`; reverse `[3,2,1,0]` as `0x1b`.
- Row/wave controls tested include `row_mirror`, `row_half_mirror`, `row_bcast:15/31`, `wave_shl/rol/shr/ror`, `row_shl/shr/ror`.
- `row_mask` and `bank_mask` are varied through `0x0`, `0x1`, `0x3`, `0xf`.
- Omitting `row_mask` while specifying `bank_mask:0x0` visibly defaults row mask to `0xf`; omitting `bank_mask` while specifying `row_mask:0x0` defaults bank mask to `0xf`.
- `bound_ctrl:0` sets the visible DPP control byte bit pattern `0x08`.
- Floating DPP forms test neg/abs source modifiers with visible control bits `0x10`, `0x20`, `0x40`, `0x80`.

Dependencies/integration role: this is test data for LLVM’s MC layer and FileCheck-style validation. The chunk itself contains no implementation logic, but it anchors assembler/disassembler ABI-level behavior by asserting exact bytes for AMDGPU gfx9 instruction encodings.

Risks/study notes:
- The file is highly repetitive and likely generated or table-driven; manual edits are error-prone.
- The chunk starts and ends mid-file, so RUN lines, target triples, and surrounding context are not visible.
- Encoding defaults are important regression targets; changing parser defaults for SDWA/DPP operands would break many checks at once.
- Useful study path: compare one SDWA and one DPP instruction family byte-by-byte, then track which byte changes for destination register, source register, selector, clamp, row/bank mask, and neg/abs modifiers.

### Chunk 3: `chunk-d2a9225f35d6-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`

This chunk is an LLVM MC assembler encoding test for AMDGPU GFX9 VOP2 instructions, specifically SDWA and DPP forms. Each assembly instruction is paired with a `// CHECK:` byte sequence, so the file is intended to be run through LLVM’s MC test pipeline with FileCheck to verify exact machine-code encoding.

The visible instruction groups cover `v_max_u16`, `v_max_i16`, `v_min_u16`, `v_min_i16`, `v_ldexp_f16`, `v_add_u32`, `v_sub_u32`, and `v_subrev_u32`, each in `_sdwa` and `_dpp` variants. The important configuration operands are SDWA selectors and modifiers such as `dst_sel`, `dst_unused`, `src0_sel`, `src1_sel`, `clamp`, `sext(...)`, `-v1`, and `|v1|`; and DPP controls such as `quad_perm`, `row_mirror`, `row_half_mirror`, `row_bcast`, `wave_shl`, `wave_rol`, `wave_shr`, `wave_ror`, `row_shl`, `row_shr`, `row_ror`, `row_mask`, `bank_mask`, and `bound_ctrl`.

The test depends on AMDGPU assembler syntax, GFX9 encoding rules, and FileCheck-style byte comparison comments. It exercises register encoding for normal and boundary vector registers like `v1`, `v2`, `v5`, and `v255`, plus scalar/special sources such as `s1`, `s101`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`, `ttmp15`, `m0`, `exec_lo`, `exec_hi`, literal/immediate operands like `0`, `-1`, `0.5`, `-4.0`, and condition-code pseudo-sources like `src_vccz`, `src_execz`, `src_scc`.

Its integration role is regression coverage for the AMDGPU MC layer: parser acceptance, operand modifier parsing, default operand behavior, and binary emission for GFX9 VOP2 SDWA/DPP encodings. The repeated patterns show that omitted defaults are deliberately checked, for example missing `dst_sel` defaults to the same bytes as `dst_sel:DWORD`, missing `src*_sel` defaults to `DWORD`, missing `row_mask` can default to `0xf`, and missing `bank_mask` can default to `0xf`.

Main risks are high duplication and brittle byte-level expectations. A legitimate encoding-table change, parser default change, or operand validation update could require many synchronized edits. Because this is a partial chunk, the file’s run lines, target triple, feature flags, and surrounding instruction coverage are not visible here, so those should not be inferred from this excerpt alone.

Study notes: SDWA byte fields are easiest to compare by watching the trailing selector bytes: `BYTE_0..BYTE_3` map through `0x00..0x03`, `WORD_0/WORD_1` through `0x04/0x05`, `DWORD` through `0x06`, and `sext`/unused modes alter selector-style fields such as `0x0e` and `0x16`. DPP tests isolate control encoding: `quad_perm:[0,1,2,3]` uses `0xe4`, reversed quad perm uses `0x1b`, row and wave operations occupy recognizable control byte ranges, and masks populate the final byte.
