# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s/chunk-ce49c0dd4463-00001-of-00002_research.md` |
| 2 | 262144-267501 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s/chunk-ce49c0dd4463-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ce49c0dd4463-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s`

**Purpose:** Partial LLVM MC regression test for AMDGPU GFX11 MIMG instruction assembly encodings. It runs:

```sh
llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding %s | FileCheck %s --check-prefix=GFX11
```

The visible chunk checks that `llvm-mc` parses many image-memory instruction forms and emits exact byte encodings for `gfx1100`.

**Important symbols/configuration:**
- `GFX11` is the sole `FileCheck` prefix in this chunk.
- Instruction families covered include:
  - Atomics: `image_atomic_add/and/cmpswap/dec/inc/or/smax/smin/sub/swap/umax/umin/xor`
  - BVH ray queries: `image_bvh64_intersect_ray`, `image_bvh_intersect_ray`
  - Gather: `image_gather4*`, including `_b`, `_c`, `_cl`, `_l`, `_lz`, `_o`, `h`, and combinations
  - Metadata/load/store/sample: `image_get_lod`, `image_get_resinfo`, `image_load*`, `image_msaa_load`, `image_sample*`, `image_store*`
- Operand/modifier coverage includes `dmask`, `dim:SQ_RSRC_IMG_*`, `unorm`, `a16`, `d16`, `tfe`, `glc`, `slc`, `dlc`, and `lwe`.
- Register coverage deliberately probes boundary encodings with low and high VGPR ranges such as `v1`, `v255`, `v[252:255]`, `v[254:255]`, SGPR ranges like `s[96:103]`, and `ttmp[8:15]`.

**Dependencies:** This is a lit/FileCheck assembler test depending on LLVM’s AMDGPU MC layer, `llvm-mc`, target feature selection for `-mcpu=gfx1100`, and exact MIMG encoding definitions. It is source-level test data, not executable application code.

**Integration role:** The file validates the AMDGPU assembler parser and encoder for GFX11 image instructions. It protects instruction definitions, operand parsing, register range handling, modifier bits, resource/sampler operand encoding, and dimension-specific address arity from silent regressions.

**Risks:** The test is highly repetitive and exact-byte based, so it is intentionally brittle to encoding changes. It appears to be positive coverage only in this chunk; parser rejection/error cases are not visible. The chunk ends mid-file at an `image_store_pck` check, so later coverage and file-level structure are unavailable here.

**Study notes:** The test is useful as an encoding map: compare related variants to see how opcode bytes change for `a16`, `d16`, `_cl`, `_o`, `_g16`, and sampling mode suffixes. Many cases pair minimal and maximum register ranges, which is important for catching off-by-one register-count and operand-width bugs in MIMG parsing.

### Chunk 2: `chunk-ce49c0dd4463-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_mimg.s`

Purpose: this visible chunk is an LLVM MC assembler encoding test for AMDGPU GFX11 MIMG image instructions. It verifies that specific `image_store_pck` and `image_atomic_*` assembly forms encode to exact byte sequences shown in `// GFX11:` comments.

Important symbols/configuration:
- `image_store_pck`: tested with packed store data operands, VGPR address operands, scalar/TTMP resource descriptors, `dmask`, image `dim`, and modifiers including `unorm`, `a16`, `glc`, `slc`, `dlc`, and `lwe`.
- Dimensions covered here include `SQ_RSRC_IMG_1D_ARRAY`, `SQ_RSRC_IMG_2D_ARRAY`, and `SQ_RSRC_IMG_2D_MSAA`.
- Atomic instructions tested include `image_atomic_add`, `swap`, `sub`, `smin`, `umin`, `smax`, `umax`, `and`, `or`, `xor`, `inc`, `dec`, and `cmpswap`.
- `tfe` is explicitly tested for atomic instructions, with destination VGPR ranges widened when TFE result data is present.
- `dmask:0x1`, `0x3`, `0x4`, and `0xf` are used to validate component-mask-dependent operand sizing and encoding.

Dependencies/integration role:
- This is a lit/FileCheck-style MC test fragment: the assembler input is paired with expected GFX11 machine-code bytes.
- It depends on LLVM’s AMDGPU assembler accepting symbolic image dimensions, register range syntax such as `v[0:2]`, resource descriptor ranges like `s[16:23]`, and TTMP descriptors like `ttmp[8:15]`.
- The file contributes regression coverage for the GFX11 MIMG instruction encoder, especially operand count/range validation and modifier bit placement.

Risks:
- These tests are byte-exact; any legitimate encoding change, aliasing change, or parser normalization change requires updating expected bytes carefully.
- Atomic `tfe` cases are easy to break because destination VGPR count changes relative to non-`tfe` forms.
- Boundary register cases such as `v255`, `v[253:255]`, `v[254:255]`, and `ttmp[8:15]` are important for catching off-by-one register range handling.
- `cmpswap` has wider data requirements than other atomics; the visible tests cover both `dmask:0x3` and `dmask:0xf` with and without `tfe`.

Study notes:
- The repeated byte pattern shows instruction class/opcode bytes changing by operation while operands and flags occupy later fields.
- `a16` changes the expected encoding for store forms, visible in the third byte changing from `0x20` to `0x21`.
- `tfe` changes the encoded flag byte from `0x04` to `0x24` in the visible atomic cases.
- This chunk is mostly regression data, not executable algorithmic code; the key value is the matrix of operand forms and expected encodings.
