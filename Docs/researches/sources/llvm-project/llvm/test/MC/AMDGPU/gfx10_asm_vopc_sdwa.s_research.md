# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s/chunk-d006ea32e61f-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s/chunk-d006ea32e61f-00002-of-00003_research.md` |
| 3 | 524288-691499 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s/chunk-d006ea32e61f-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d006ea32e61f-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`

This is an LLVM MC assembler regression test for AMDGPU `gfx1010` VOPC SDWA encodings. The visible chunk tests many `_sdwa` compare instructions under both `+wavefrontsize32` and `+wavefrontsize64`, checking successful machine encodings and expected assembler diagnostics.

Important configuration is in the `RUN:` lines. The file invokes `llvm-mc` with `-triple=amdgcn`, `-mcpu=gfx1010`, and either `-mattr=+wavefrontsize32` or `+wavefrontsize64`. It uses `FileCheck` prefixes `W32`, `W64`, `W32-ERR`, and `W64-ERR`; the error checks use `--implicit-check-not=error:` to ensure only annotated diagnostics appear.

The main symbols are assembly mnemonics rather than code symbols. Visible coverage includes floating-point compare variants such as `v_cmp_f_f32_sdwa`, `v_cmp_lt_f32_sdwa`, `v_cmp_eq_f32_sdwa`, `v_cmp_le_f32_sdwa`, `v_cmp_gt_f32_sdwa`, ordered/unordered forms like `v_cmp_o_f32_sdwa` and `v_cmp_u_f32_sdwa`, negated predicates like `v_cmp_nge_f32_sdwa`, and integer compare variants such as `v_cmp_f_i32_sdwa`, `v_cmp_lt_i32_sdwa`, `v_cmp_eq_i32_sdwa`, `v_cmp_le_i32_sdwa`, `v_cmp_gt_i32_sdwa`, `v_cmp_ne_i32_sdwa`, and `v_cmp_ge_i32_sdwa` beginning near the end of the chunk.

The test systematically contrasts wavefront-size operand rules. In wave64 mode, compare destination operands are scalar register pairs such as `s[6:7]`, `s[8:9]`, `s[100:101]`, and `vcc`; single-register forms are rejected. In wave32 mode, single scalar destinations such as `s6`, `s8`, `s100`, and `vcc_lo` are accepted, while paired destinations are rejected. This validates mode-specific register-class selection and diagnostic behavior.

The SDWA operand modifiers under test include `src0_sel` and `src1_sel` values `DWORD`, `BYTE_0` through `BYTE_3`, and `WORD_0`/`WORD_1`. Floating-point forms also cover source negation and absolute value modifiers like `-v1`, `|v1|`, `-v2`, and `|v2|`. Integer forms cover sign-extension modifiers such as `sext(v1)` and `sext(v2)`. Source operand coverage includes VGPRs, SGPRs, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, and `exec_hi`.

Dependencies are LLVM’s AMDGPU assembler parser/encoder, `llvm-mc`, and `FileCheck`. The file integrates into the LLVM MC test suite as ABI/binary-tooling-relevant coverage: it pins exact encoded byte sequences for gfx10 VOPC SDWA instructions and asserts invalid operand diagnostics for the opposite wavefront mode.

Risks are mostly maintenance risks from repetition and exact byte checks. A legitimate encoding-table or operand-validation change can require many synchronized updates. Because the file is generated-looking and highly regular, manual edits are error-prone: a wrong `W32`/`W64` prefix, stale `@LINE-2`, or mismatched diagnostic could silently weaken coverage or make failures hard to interpret. The provided chunk is partial and ends mid-check, so later instructions and final file structure are not visible here.

Study notes: read this as a matrix test. For each mnemonic, compare the accepted wave64 paired-destination form with the accepted wave32 single-destination form, then inspect how source register class, source selection, and SDWA modifiers alter the final encoding bytes. The low-level value of the file is not algorithmic logic but specification-by-test for AMDGPU assembler operand legality and binary encoding.

### Chunk 2: `chunk-d006ea32e61f-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`

This chunk is part of an LLVM MC AMDGPU assembler test for GFX10 VOPC SDWA compare instructions. It is a generated-style `.s` test corpus: each assembly instruction is followed by `FileCheck` expectations for successful encodings in one wavefront mode and expected diagnostics in the other.

Important visible symbols and configurations:
- Instructions under test are `v_cmp_*_sdwa` forms, including signed/unsigned integer compares, floating compares, `class` compares, and boolean-like `f`/`t` predicates.
- The test distinguishes `W32` and `W64` check prefixes, validating wave32 versus wave64 operand legality.
- Destination operands alternate between scalar single registers such as `s6`, `s8`, `s100`, `vcc_lo` and scalar register pairs such as `s[6:7]`, `s[8:9]`, `s[100:101]`, `vcc`.
- Source operand variations include VGPRs (`v1`, `v2`, `v255`), SGPRs (`s1`, `s101`), special registers (`vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`), SDWA selectors (`BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`), sign extension via `sext(...)`, and float modifiers `-vN` and `|vN|`.
- Expected encodings are byte arrays such as `[0xf9,0x04,0x10,0x7d,...]`; the later bytes vary with destination register, source register, selector, and modifier encoding.

Dependencies and integration role:
- This is consumed by LLVM’s lit/FileCheck test infrastructure through check-prefix comments such as `// W32:` and `// W64-ERR:`.
- It exercises the AMDGPU MC assembler/parser/encoder and operand validation logic for VOPC SDWA instructions on GFX10.
- The file functions as ABI/binary-tooling coverage: it locks exact machine-code encodings and exact rejection behavior for wave-size-specific operand classes.

Behavioral pattern in this chunk:
- Many instructions are valid in `W64` when the destination is a 64-bit scalar pair or `vcc`, and invalid in `W32`.
- Corresponding single-lane destinations such as `s6` or `vcc_lo` are valid in `W32` and invalid in `W64`.
- Some `vcc` cases in `W32` expect `operands are not valid for this GPU or mode`, while most invalid cases expect `invalid operand for instruction`; this distinction is part of the tested diagnostic surface.
- Floating-point compare variants accept visible negation/absolute modifiers in the encoded expectations, while integer compare variants mainly test `sext(...)` and SDWA selectors.

Risks:
- The file is highly repetitive and encoding-sensitive; manual edits are prone to off-by-one opcode/operand-byte mistakes.
- Changing AMDGPU operand validation can break either success encodings or exact diagnostic text/prefix expectations.
- Because this is a chunk, the visible first and last lines are truncated, so RUN lines, target options, and full test scope are not visible here.
- Large generated-style tests can mask missing coverage if only one repeated pattern is updated and related instruction families are left stale.

Study notes:
- Treat this as a table of assembler contracts rather than ordinary hand-written assembly.
- Compare adjacent instruction blocks to learn which byte positions correspond to predicate opcode, destination encoding, source register encoding, SDWA selector, and source modifiers.
- The key semantic axis is wavefront mode: `W32` expects 32-bit mask destinations, while `W64` expects 64-bit mask destinations.
- When modifying AMDGPU SDWA parsing or encoding, rerun the relevant MC tests and inspect both encoding deltas and diagnostic-class deltas.

### Chunk 3: `chunk-d006ea32e61f-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`

This chunk is a partial LLVM MC assembly regression test for AMDGPU `gfx10` VOPC SDWA compare instructions. It verifies exact machine encodings for many `v_cmp_*_sdwa` forms and checks that the same operands are accepted or rejected differently under `W32` and `W64` check prefixes.

Important visible symbols are the SDWA compare mnemonics: unsigned integer forms such as `v_cmp_lt_u16_sdwa`, `v_cmp_eq_u16_sdwa`, `v_cmp_*_u32_sdwa`, and half-float forms such as `v_cmp_f_f16_sdwa`, `v_cmp_lt_f16_sdwa`, `v_cmp_tru_f16_sdwa`. The operands exercise scalar destinations like `s6`, `s8`, `s100`, `vcc_lo`, vector sources like `v1`, `v2`, `v255`, scalar/special sources like `s1`, `s101`, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, `exec_hi`, and SDWA selectors `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`. Floating half forms also test source modifiers `-vN` and `|vN|`; integer forms use `sext(vN)`.

The comments are the executable test oracle. `// W32: encoding: [...]` asserts exact emitted bytes for wave32-compatible scalar destination forms, while `// W64-ERR: ... error: invalid operand for instruction` asserts rejection under wave64. The beginning of the chunk also shows the inverse shape for `s[6:7]` destinations, where `W64` accepts and `W32-ERR` rejects. This makes the file ABI/binary-tooling relevant: it pins assembler operand validation and instruction encoding bytes.

Dependencies are implicit in the visible check prefixes: this file is meant to be run by LLVM lit/FileCheck around `llvm-mc` or related MC tooling, though the actual `RUN:` lines are outside this chunk. The test integrates with AMDGPU assembler coverage by ensuring SDWA operand parsing, register-class legality, source selection encoding, and modifier bits do not regress.

Primary risks are maintenance brittleness and coverage opacity. The byte encodings are exact and repetitive, so any intentional encoding-table change requires broad updates. Because this is a generated-looking matrix, a single copy/paste error in an expected byte could hide in the volume. The chunk is also partial, so the full test setup, target features, and complete instruction matrix are not visible here.

Study notes: compare the low bytes across repeated blocks to learn which fields encode opcode, destination, source register, selector, and modifier bits. For example, selector values visibly map to final bytes like `0x00` for `BYTE_0`, `0x04` for `WORD_0`, `0x06` for `DWORD`, and modifier forms use values such as `0x16` or `0x26`. The strongest semantic pattern in this chunk is wave-size-sensitive destination legality: scalar single-register destinations are accepted for `W32`, while scalar-pair destinations are accepted for `W64`.
