# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`
Chunk count: 8

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00001-of-00008_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00002-of-00008_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00003-of-00008_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00004-of-00008_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00005-of-00008_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00006-of-00008_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00007-of-00008_research.md` |
| 8 | 1835008-2019644 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s/chunk-6b910514b492-00008-of-00008_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6b910514b492-00001-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is the start of an LLVM MC assembler regression test for AMDGPU GFX7 VOP3/VOP3-like encodings. It runs `llvm-mc -triple=amdgcn -mcpu=bonaire -show-encoding %s | FileCheck %s`, so its purpose is to verify that assembly syntax for Bonaire/GFX7 is accepted and encoded into exact byte sequences.

Important visible coverage includes many `_e64` vector ALU and comparison forms: `v_add_f32_e64`, `v_add_i32_e64`, `v_addc_u32_e64`, `v_and_b32_e64`, shifts/count/bitfield ops, unary FP ops like `v_ceil_f32_e64` and `v_ceil_f64_e64`, `v_clrexcp_e64`, and large families of `v_cmp_*_e64` instructions for `f32`, `f64`, signed/unsigned `i32`, and signed/unsigned `i64`. The test stresses operand encoding for scalar registers, vector registers, register pairs, aliases, inline constants, modifiers, and destination/result registers.

Key syntax and ABI/encoding-relevant cases include:
- Scalar and vector registers: `s1`, `s103`, `s[10:11]`, `s[102:103]`, `v1`, `v255`, `v[1:2]`, `v[254:255]`.
- Special registers and aliases: `exec`, `exec_lo`, `exec_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `flat_scratch`, `flat_scratch_lo`, `flat_scratch_hi`, `m0`, `tba`, `tba_lo`, `tba_hi`, `tma`, `tma_lo`, `tma_hi`, `ttmp11`, `ttmp[10:11]`.
- Special source operands: `src_vccz`, `src_execz`, `src_scc`, `src_lds_direct`.
- Inline constants/literals accepted in these encodings: `-1`, `0`, `0.5`, `-4.0`.
- Source modifiers: negation such as `-v1`, `-v[1:2]`, absolute value such as `|v1|`, `|v[1:2]|`, and combined modifiers on both sources.
- Output modifiers on applicable ops: `clamp`, `mul:2`, `mul:4`, `div:2`.

The file depends on LLVM’s lit/FileCheck testing conventions and on the AMDGPU MC assembler/disassembler encoding tables. The generated assertion note indicates checks were produced by `utils/update_mc_test_checks.py` with `--unique --sort --version 6`, so manual edits to CHECK lines are risky unless regenerated consistently.

Integration-wise, this is a low-level assembler encoding contract test. It guards AMDGPU TableGen instruction definitions, operand parser behavior, register alias handling, source modifier bits, output modifier bits, and immediate/register encoding for the GFX7/Bonaire target. Any backend change that alters instruction definitions, register numbering, operand constraints, or printed assembly spelling can break this test.

Risks in this chunk are mostly maintenance-related. The test is enormous and highly repetitive, so a small systematic encoding change can cause many failures. Because checks assert exact byte arrays, this catches regressions well but also requires precise updates when intentional encoding or printer changes occur. The chunk ends mid-line at `v_cmp_le_f64_e64 s[10:11], ttmp[10`, so this is only a partial view; later instructions and possible additional RUN lines or edge cases are not visible here.

Study notes: read each instruction family as a matrix over operand classes rather than as isolated tests. The repeated byte patterns reveal which fields encode destination, `sdst`, `src0`, `src1`, source modifiers, and output modifiers. The most useful cases for understanding GFX7 VOP3 encoding are the boundary registers (`v255`, `s103`, `v[254:255]`), aliases (`vcc`, `exec`, `flat_scratch`), and modifier examples (`-`, `| |`, `clamp`, `mul`, `div`).

### Chunk 2: `chunk-6b910514b492-00002-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is part of an LLVM MC assembler/disassembler regression test for AMDGPU GFX7 VOP3/VOP3a compare instructions in explicit `_e64` form. It consists of assembly instructions paired with `// CHECK:` expectations that validate the printed instruction form and exact 8-byte machine encoding.

Important visible instruction families include `v_cmp_le_*`, `v_cmp_lg_*`, `v_cmp_lt_*`, `v_cmp_ne_*`, `v_cmp_neq_*`, `v_cmp_nge_*`, `v_cmp_ngt_*`, `v_cmp_nle_*`, `v_cmp_nlg_*`, `v_cmp_nlt_*`, `v_cmp_o_*`, `v_cmp_t_*`, and the beginning of `v_cmp_tru_f32_e64`. Operand type variants cover `f32`, `f64`, `i32`, `i64`, `u32`, and `u64`. The test repeatedly varies destination condition registers and source operands to verify encoding of VGPRs, SGPRs, special registers, inline literals/constants, and source modifiers.

Key operand coverage visible here:
- Destinations: `s[10:11]`, `s[12:13]`, `s[102:103]`, `flat_scratch`, `vcc`, `tba`, `tma`, `ttmp[10:11]`.
- Scalar/special sources: `exec`, `exec_lo`, `exec_hi`, `flat_scratch`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `m0`, `s1`, `s2`, `s[2:3]`, `s[4:5]`, `s[6:7]`, `s103`, `s[102:103]`, `tba`, `tba_lo`, `tba_hi`, `tma`, `tma_lo`, `tma_hi`, `ttmp11`, `ttmp[10:11]`.
- Synthetic/special source selectors: `src_execz`, `src_vccz`, `src_scc`, and for 32-bit variants `src_lds_direct`.
- VGPR edge cases: `v1`, `v2`, `v255`, `v[1:2]`, `v[2:3]`, `v[254:255]`.
- Inline constants/modifiers: `-1`, `0`, `0.5`, `-4.0`, unary negation such as `-v1`, `-v2`, and absolute-value modifiers such as `|v1|`, `|v2|`, `|v[1:2]|`, `|v[2:3]|`.

Dependencies are implicit in LLVM’s lit/FileCheck MC test flow: the `.s` file is assembled for AMDGPU GFX7, and `FileCheck` compares generated disassembly/encoding output against the `// CHECK:` lines. The chunk does not show the `RUN:` lines, target triple, or feature flags, so those should not be inferred beyond the file path and instruction content.

Its integration role is ABI/binary-tooling relevant: it locks down AMDGPU VOP3 compare encoding, including register-number mapping, source selector encoding, destination field encoding, and modifier bits. The repeated matrix-style cases are intended to catch regressions in assembler parsing, operand validation, disassembly printing, and generated encoding tables.

Risks and maintenance notes:
- The test is highly repetitive; a single incorrect expected byte can hide among many near-identical cases.
- Because this is exact-encoding coverage, changes to register numbering, alias printing, operand canonicalization, or GFX7-specific legality rules will cause broad failures.
- The chunk starts and ends mid-file, so global test directives and full opcode coverage are not visible.
- Source modifier coverage appears limited to floating-point compare forms in this chunk; integer compare forms mainly cover operand/register encoding without `abs`/negated VGPR modifier cases.

Study notes: read each instruction group by mnemonic suffix first, then compare byte differences across otherwise identical operands. The third and fourth bytes identify the opcode family changes, the first byte tracks destination selector changes, and later bytes track source selector/register/modifier encoding. This file is best understood as a generated or table-driven regression corpus rather than hand-authored algorithmic code.

### Chunk 3: `chunk-6b910514b492-00003-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is a large LLVM MC assembler regression-test segment for AMDGPU `gfx7` VOP3/e64 compare instructions. It verifies textual assembly accepted by the AMDGPU assembler and the exact emitted 8-byte encodings reported by `FileCheck`-style `// CHECK:` lines.

Important covered instruction families include `v_cmp_*_f32_e64`, `v_cmp_*_f64_e64`, and `v_cmps_*_f32/f64_e64`, with predicates such as `tru`, `u`, `eq`, `f`, `ge`, `gt`, `le`, `lg`, `lt`, `neq`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, and `o`. The visible cases systematically vary destination operands (`s[10:11]`, `s[12:13]`, `s[102:103]`, `flat_scratch`, `vcc`, `tba`, `tma`, `ttmp[10:11]`) and source operands across VGPRs, SGPRs, special registers, literals, inline constants, and modifiers.

Key assembler/encoding behaviors under test:
- Scalar-pair destinations for compare masks encode into the first byte/low destination field.
- `f32` scalar source aliases use single-register forms like `exec_hi`, `flat_scratch_lo`, `vcc_hi`, `ttmp11`.
- `f64` sources use register-pair forms like `v[1:2]`, `s[102:103]`, `exec`, `flat_scratch`, `vcc`, `ttmp[10:11]`.
- Inline constants and literals include `-1`, `0`, `0.5`, and `-4.0`.
- Source modifiers are checked with negation (`-v1`, `-v[1:2]`) and absolute value (`|v2|`, `|v[2:3]|`), including combinations on both operands.
- Special source symbols include `src_execz`, `src_scc`, `src_vccz`, and for some `f32` forms `src_lds_direct`.
- Opcode bytes differ by predicate/type, e.g. visible encodings use `0xd0` high opcode bytes with predicate/type-specific third bytes such as `0x10`, `0x50`, `0x84`, `0xc4`, etc.

Dependencies are implicit LLVM lit/FileCheck and the AMDGPU MC assembler/disassembler test harness, though the run lines are not visible in this chunk. The source itself depends on AMDGPU register naming, VOP3 e64 operand parsing, inline-constant encoding, special-register aliases, and exact gfx7 instruction encoding tables.

Integration role: this file protects AMDGPU assembler encoding compatibility for gfx7 VOP3 compare instructions. Any TableGen, parser, register alias, or encoder change that alters emitted bytes or printed operand normalization would break these checks.

Risks and maintenance notes:
- The file is highly repetitive; broad mechanical updates can accidentally shift one predicate’s opcode or operand class while preserving nearby-looking patterns.
- Partial-register aliases (`*_lo`, `*_hi`) and pair aliases (`exec`, `vcc`, `tba`, `tma`) are easy to confuse across `f32` versus `f64` forms.
- Source modifier bits are encoded in later bytes; regressions may be subtle if only mnemonic/opcode bytes are inspected.
- Because this chunk starts and ends mid-file, do not assume it contains all predicates, run directives, or negative tests for this source.

### Chunk 4: `chunk-6b910514b492-00004-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is part of an LLVM MC AMDGPU assembly regression test for GFX7 VOP3 `e64` encodings. It is not implementation code; it is a dense assembler/disassembler conformance fixture where each instruction is followed by a `// CHECK:` line asserting normalized assembly text and exact 8-byte machine encoding.

Visible coverage focuses on scalar-result vector compare instructions: `v_cmps_*_f32_e64`, `v_cmps_*_f64_e64`, and many `v_cmpsx_*_f32_e64` / `v_cmpsx_*_f64_e64` variants. The tested predicates include `f`, `lt`, `eq`, `le`, `gt`, `lg`, `ge`, `o`, `u`, `nge`, `nlg`, `ngt`, `nle`, `neq`, `nlt`, and `tru`. The `x` variants are encoded separately from non-`x` forms.

Important operands/configuration visible here:
- Destination operands include `s[10:11]`, `s[12:13]`, `s[102:103]`, `vcc`, `flat_scratch`, `tba`, `tma`, and `ttmp[10:11]`.
- Source operands exercise VGPRs, SGPRs, paired 64-bit register ranges, special scalar registers, inline constants, and status pseudo-sources: `exec`, `exec_lo/hi`, `vcc`, `vcc_lo/hi`, `m0`, `src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`, `tba`, `tma`, `ttmp`.
- Operand modifiers are explicitly tested: negation (`-v1`, `-v[1:2]`) and absolute value (`|v1|`, `|v[2:3]|`), including combinations on both sources.
- Encodings are little-endian byte arrays; every visible VOP3 `e64` case is 8 bytes.

Dependencies are implicit test infrastructure: LLVM lit/FileCheck, AMDGPU MC parsing, operand validation, register-name mapping, and instruction encoding tables. The file’s integration role is to lock down AMDGPU assembler behavior for GFX7 VOP3 compare instructions, catching regressions in accepted syntax, printed canonical form, register operand numbering, source modifier bits, and opcode selection.

Risks in this file are mostly maintenance risks. The test is highly repetitive, so generated or copied cases can hide a single stale expected byte. Because this chunk begins and ends mid-file, the visible text does not show the `RUN:` lines, target CPU flags, or whether negative/error cases exist elsewhere. A backend encoding-table change may require many coordinated `CHECK` updates, and accidental acceptance of an invalid special register would be hard to spot without complementary failure tests.

Study notes: compare nearby f32/f64 pairs and `cmps`/`cmpsx` pairs to understand how opcode bytes change while operand encoding remains stable. The repeated operand matrix is useful for learning AMDGPU source encoding classes: SGPR pairs, VGPR pairs, inline constants, special registers, and VOP3 modifier bits all appear in predictable byte positions.

### Chunk 5: `chunk-6b910514b492-00005-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is a generated-style LLVM MC assembly test for AMDGPU `gfx7` VOP3 E64 compare instructions. It consists of instruction lines followed by `// CHECK:` expectations that validate exact disassembly spelling and 8-byte machine encodings.

Important covered instruction families include `v_cmpsx_u_f32_e64`, `v_cmpsx_u_f64_e64`, `v_cmpx_class_{f32,f64}_e64`, and many `v_cmpx_*` compare variants for float, signed integer, and unsigned integer widths: `eq`, `f`, `ge`, `gt`, `le`, `lg`, across `f32/f64/i32/i64/u32/u64`. The visible operands exercise destination condition-register forms such as `s[10:11]`, `s[12:13]`, `s[102:103]`, `vcc`, `flat_scratch`, `tba`, `tma`, and `ttmp[10:11]`.

The main dependency is LLVM’s MC/FileCheck test infrastructure, though the visible chunk contains only `CHECK` lines, not the `RUN` directives. The test is ABI/binary-tooling relevant because it pins exact AMDGPU encoding bytes for assembler parsing and disassembler output. It stresses operand encoding for scalar registers, vector registers, register pairs, special registers, inline constants, and source modifiers.

Notable operand coverage includes:
- Scalar and special sources: `exec`, `exec_hi/lo`, `flat_scratch`, `flat_scratch_hi/lo`, `m0`, `vcc`, `vcc_hi/lo`, `tba`, `tba_hi/lo`, `tma`, `tma_hi/lo`, `ttmp11`, `ttmp[10:11]`.
- Status pseudo-sources: `src_execz`, `src_scc`, `src_vccz`, and `src_lds_direct`.
- Inline constants: `-1`, `0`, `0.5`, `-4.0`.
- Vector edge registers: `v255`, `v[254:255]`.
- Source modifiers: negation `-v1`, `-v[1:2]`, absolute value `|v1|`, `|v[1:2]|`, and combinations on both operands.

Integration role: this chunk protects AMDGPU VOP3 E64 assembler encoding tables and operand parser rules for `gfx7`. Any backend change affecting register numbering, inline constant encoding, source modifier bit placement, or compare opcode assignment would surface as FileCheck failures.

Risks/study notes:
- The file is very repetitive, likely generated; manual edits are high-risk because a single byte mismatch can invalidate the target encoding contract.
- This chunk starts and ends mid-file, so test invocation details and full instruction coverage are unavailable here.
- The byte patterns show modifier bits changing independently from base opcode bytes, useful when studying how VOP3 source abs/neg flags are encoded.
- Compare opcodes differ by predicate/type while operand encoding patterns remain mostly consistent, making this a good reference for isolating opcode-field changes from operand-field changes.

### Chunk 6: `chunk-6b910514b492-00006-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is a partial LLVM MC regression test for AMDGPU `gfx7` VOP3 `e64` assembly encoding. It consists of assembly instructions paired with `// CHECK:` FileCheck expectations that verify the printed instruction form and exact 8-byte machine-code encoding.

Important covered instruction families include `v_cmpx_*_e64` comparisons across float, signed integer, and unsigned integer forms; `v_cndmask_b32_e64`; unary transcendental/conversion ops like `v_cos_f32_e64`, `v_cvt_f16_f32_e64`, `v_cvt_f32_f16_e64`, `v_cvt_f32_f64_e64`, `v_cvt_f32_i32_e64`, and `v_cvt_f32_u32_e64`. The tests exercise scalar/vector operands, register pairs, special registers (`vcc`, `exec`, `flat_scratch`, `tba`, `tma`, `ttmp`), inline constants (`-1`, `0`, `0.5`, `-4.0`), source condition pseudo-operands (`src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`), and VOP3 source modifiers such as negation, absolute value, `clamp`, `mul:2`, `mul:4`, and `div:2`.

Dependencies are implicit in the test format: LLVM lit/FileCheck-style `CHECK` comments and the AMDGPU MC assembler/disassembler encoding tables. The file’s integration role is ABI/binary-tooling relevant: it locks exact instruction encodings for `gfx7` VOP3 forms, making regressions in operand parsing, modifier bits, register numbering, or opcode selection immediately visible.

Risks are mainly maintenance and coverage risks. The test is highly repetitive and exact-byte based, so small encoding-table changes will cause broad diffs. Because this is only a chunk, the run lines, target triple, and full file structure are not visible here. Several encodings differ only by a byte or modifier bit, so edits are easy to misalign.

Study notes: compare paired forms like `v1, v2` vs `v1, -v2` vs `|v1|, |v2|` to learn how VOP3 source modifier bits are encoded. Compare `f32`/`f64`, `i32`/`i64`, and `u32`/`u64` variants to see opcode-byte changes while operand encoding stays stable. The `v_cndmask_b32_e64` cases are useful for understanding the fourth condition operand encoding.

### Chunk 7: `chunk-6b910514b492-00007-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is a generated-style LLVM MC regression test for AMDGPU `gfx7` VOP3 64-bit instruction encodings. It consists of AMDGPU assembly lines paired with `// CHECK:` expectations that assert the printed instruction form and exact byte encoding.

Important covered instruction families include conversion ops (`v_cvt_*_e64`, packed/norm/rtz variants), transcendental/math ops (`v_exp*`, `v_log*`, `v_floor*`, `v_fract*`, `v_frexp_*`, `v_ldexp_f32_e64`), bit/shift/count ops (`v_ffbh*`, `v_ffbl_b32_e64`, `v_lshl*`, `v_lshr*`, `v_mbcnt_*`), and arithmetic min/max/MAC variants (`v_mac*`, `v_max*`, `v_min*`). The test stresses both unary VOP3 forms and binary/ternary source encodings.

The important “symbols” here are instruction mnemonics, operand spellings, modifiers, and encoded byte sequences. The chunk verifies VGPR operands such as `v1`, `v2`, `v255`, vector register pairs like `v[1:2]` and `v[254:255]`, SGPR operands like `s1`, `s103`, `s[102:103]`, architectural aliases such as `exec_lo`, `exec_hi`, `vcc_lo`, `vcc_hi`, `flat_scratch_*`, `tba_*`, `tma_*`, `m0`, `ttmp11`, and special source selectors `src_vccz`, `src_execz`, `src_scc`, `src_lds_direct`. It also tests inline constants/literals (`-1`, `-4.0`, `0`, `0.5`) and VOP3 modifiers: negation (`-v1`, `-v2`), absolute value (`|v1|`, `|v2|`), `clamp`, `div:2`, `mul:2`, and `mul:4`.

Dependencies are implicit in the test format: LLVM’s MC assembler/disassembler path for AMDGPU and FileCheck-style `CHECK` comments. No `RUN:` lines are visible in this chunk, so the exact command invocation is not available here.

Its integration role is to pin ABI/binary-tooling behavior for AMDGPU instruction encoding. Any change in operand parsing, alias handling, literal encoding, source modifier bit placement, destination register-pair handling, or opcode assignment would surface as changed byte arrays in these checks.

Main risks are maintenance and brittleness: this file is highly repetitive, so mechanical generation errors or copy/paste mistakes can hide in similar-looking blocks. Because the checks assert exact bytes, legitimate encoding-table changes require careful review. Study this chunk by comparing repeated patterns across instruction families: `d3` encodings dominate many unary VOP3 ops, `d2` many multi-source ops, source modifier bits appear in later bytes, and scalar/special source IDs remain consistent across many mnemonics.

### Chunk 8: `chunk-6b910514b492-00008-of-00008`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx7_asm_vop3.s`

This chunk is a large LLVM MC assembler regression-test slice for AMDGPU `gfx7` VOP3 E64 encodings. It consists of assembly instructions followed by `// CHECK:` expectations that verify the printed instruction form and exact 8-byte machine encoding.

Important covered instruction families include `v_min_legacy_f32_e64`, `v_min_u32_e64`, `v_mov_b32_e64`, `v_movreld_b32_e64`, `v_movrels_b32_e64`, `v_movrelsd_b32_e64`, multiply variants, bitwise ops, reciprocal/rsqrt/sqrt/trunc/rndne/sin operations, and subtract/subtract-with-borrow forms. The chunk heavily exercises source operand encoding across scalar registers, vector registers, register pairs, special registers, inline constants, modifiers, and output modifiers.

Key syntax and configuration under test:
- VOP3 E64 suffix forms such as `_e64`.
- Scalar and vector operands: `s1`, `s103`, `s[12:13]`, `v1`, `v255`, `v[254:255]`.
- Special registers/sources: `exec`, `exec_lo`, `exec_hi`, `flat_scratch`, `flat_scratch_lo`, `flat_scratch_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `m0`, `tba`, `tba_lo`, `tba_hi`, `tma`, `tma_lo`, `tma_hi`, `ttmp11`, `ttmp[10:11]`, `src_execz`, `src_vccz`, `src_scc`, `src_lds_direct`.
- Inline constants and literals encoded as operands: `-1`, `0`, `0.5`, `-4.0`.
- Operand modifiers: negation (`-v1`, `-v2`, `-v[1:2]`) and absolute value (`|v1|`, `|v2|`, `|v[1:2]|`).
- VOP3 output controls: `clamp`, `mul:2`, `mul:4`, `div:2`.
- Carry/borrow-style integer forms with extra scalar pair operands, e.g. `v_sub_i32_e64`, `v_subb_u32_e64`, `v_subbrev_u32_e64`.

Dependencies are implicit LLVM test harness pieces: FileCheck-style `CHECK:` comments, the AMDGPU MC assembler/disassembler, and gfx7 instruction definitions. The visible file does not show `RUN:` lines or target setup, so the exact invocation is outside this chunk.

Integration role: this is ABI/binary-tooling-relevant test data. It pins exact encodings for instruction opcodes, register-number mappings, operand field packing, special source codes, modifiers, and VOP3 control bits. Changes in AMDGPU parser, printer, register definitions, or encoding tables should preserve these expectations unless an intentional encoding/printing change is made.

Risks and maintenance notes:
- The file is highly repetitive; accidental copy/paste encoding drift is easy and hard to review manually.
- Tests validate accepted encodings but visible lines do not show negative tests for rejected operands.
- Some instructions accept floating-looking inline constants even on integer mnemonics in this test matrix; edits should verify that behavior is intentional in AMDGPU MC rather than “cleaning it up.”
- Modifier bits are encoded compactly in final bytes, so changes to `clamp`, abs/neg, or `mul/div` handling can silently affect many unrelated-looking checks.
- Register aliases and paired-register forms are especially sensitive: `exec`/`exec_lo`, `vcc`/`vcc_lo`, `tba`, `tma`, and `flat_scratch` have different source-code encodings depending on 32-bit vs 64-bit operand width.

Study notes: read this chunk as a coverage matrix rather than hand-written examples. For each mnemonic, the test varies destination boundaries (`v5`, `v255`, pair destinations), source classes, special registers, inline constants, and modifiers to prove the assembler emits stable VOP3 E64 bytes for gfx7.
