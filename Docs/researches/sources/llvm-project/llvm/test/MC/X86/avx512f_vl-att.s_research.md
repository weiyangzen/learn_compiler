# Research: sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s/chunk-a21a32d66355-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s/chunk-a21a32d66355-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s/chunk-a21a32d66355-00003-of-00004_research.md` |
| 4 | 786432-966756 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s/chunk-a21a32d66355-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a21a32d66355-00001-of-00004`

## `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s`

This is an LLVM MC assembler regression test for AVX-512F vector-length encodings in AT&T syntax. The `RUN` line invokes `llvm-mc -triple x86_64-unknown-unknown --show-encoding` and pipes output to `FileCheck`, so the file verifies both accepted assembly syntax and exact emitted bytes.

Important test coverage in this chunk includes AVX-512 EVEX encodings for scalar-width-limited XMM/YMM forms, especially:
`vaddpd/ps`, `vdivpd/ps`, `vmax*`, `vmin*`, `vmul*`, `vsub*`, `vsqrt*`, `vrcp14*`, `vrsqrt14*`, vector moves, non-temporal moves, integer arithmetic/logical ops, compares producing `%k` mask registers, broadcasts, and sign/zero-extension moves.

The recurring pattern is instruction plus `// CHECK:` expected disassembly and `encoding: [...]` bytes. The cases exercise:
- High-numbered vector registers `%xmm17`-`%xmm30`, `%ymm17`-`%ymm30`, testing EVEX register extension bits.
- Opmask forms like `{%k1}` through `{%k7}` and zeroing forms `{z}`.
- Memory operands with base, index, scale, and displacement, including `291(%rax,%r14,8)`.
- EVEX broadcast memory forms such as `{1to2}`, `{1to4}`, `{1to8}`.
- Compressed displacement boundary behavior, using pairs like `2032/2048`, `4064/4096`, `508/512`, `1016/1024`, and matching negative limits.

Dependencies are LLVM’s lit-style test runner conventions, `llvm-mc`, and `FileCheck`. The only configuration visible is the x86_64 target triple and `--show-encoding`; there are no feature flags in this chunk, so the test relies on the assembler accepting these AVX-512 mnemonics for the selected target/test context.

Integration role: this file protects the X86 MC layer, especially parser, operand validation, EVEX prefix construction, ModRM/SIB/displacement emission, opmask encoding, broadcast encoding, and compressed displacement scaling. It is ABI/binary-tooling relevant because exact instruction bytes are the contract for assemblers, disassemblers, object generation, and downstream binary tools.

Risks and maintenance notes:
- The file is large and table-like; copy-paste mistakes in either mnemonic operands or expected byte arrays are easy.
- Boundary displacement cases are important: changing EVEX tuple type or memory-size metadata in TableGen can silently break these encodings.
- The chunk ends after `// CHECK:` during `vsubps` coverage, so this is only a partial view of the full test file.
- Study this as data-driven coverage rather than algorithmic source: the useful knowledge is the systematic pairing of syntax variants with exact EVEX bytes.

### Chunk 2: `chunk-a21a32d66355-00002-of-00004`

## `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s`

This chunk is a data-heavy LLVM MC regression test for X86 AVX-512 EVEX encodings in AT&T syntax, centered on AVX-512F instructions with VL forms (`%xmm`/`%ymm`) plus a few full-width `%zmm` cases for rounding/SAE behavior. The file’s job is to pin exact machine-code bytes for many instruction families so changes in the X86 assembler/parser/encoder are caught immediately.

Important visible structure:
- Each test case is an instruction line preceded by `// CHECK:` text and exact `encoding: [...]` bytes, implying `llvm-mc` output is validated with `FileCheck`.
- Coverage is systematic across masks (`{%k1}`…`{%k7}`), zero-masking (`{z}`), broadcast forms (`{1to2}`, `{1to4}`, `{1to8}`), SAE/rounding decorators (`{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), immediates (`$123`, `$171`, `0x7b`, `0xab`), and compressed-displacement boundaries like `2032/2048`, `4064/4096`, `-2048/-2064`, `-4096/-4128`.
- Instruction families exercised here include moves (`vmovapd`, `vmovaps`, `vmovdqa32/64`, `vmovdqu32/64`, `vmovupd`, `vmovups`), arithmetic (`vaddpd`, `vsubps`), shifts/rotates (`vpsll*`, `vpsrl*`, `vpsra*`, `vprol*`, `vpror*`), compares (`vcmppd`, `vcmpps`), broadcasts, exponent extraction (`vgetexp*`), fixup/shuffle/alignment ops, integer multiplies, and large FMA/FMA-sub-add variants.

Dependencies and integration role:
- Depends on LLVM’s X86 MC layer handling EVEX prefix fields correctly: vector length, opcode maps, writemasks, zeroing, broadcast/RC/SAE bits, compressed displacement scaling, and AT&T operand ordering.
- Integrates as assembler regression coverage rather than executable logic; its value is breadth across encoding combinations, especially where EVEX bitfields interact.

Risks and study notes:
- Main risk is brittleness: this is hand-authored byte-level oracle data, so any intentional encoding-policy change requires widespread updates.
- The most instructive pattern is the repeated boundary testing for compressed displacement versus full displacement; those `2032/2048`, `4064/4096`, `508/512`, `1016/1024` pairs are deliberate edge checks, not arbitrary constants.
- Another study point is operand-form explosion: the same mnemonic is repeated across register-only, memory, masked, zero-masked, broadcast, and immediate forms, which reflects where encoder regressions usually hide.
- Because this is only a chunk, conclusions should stay limited to encoding coverage style and the visible instruction families, not whole-file test harness details.

### Chunk 3: `chunk-a21a32d66355-00003-of-00004`

## `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s`

This chunk is part of an LLVM MC X86 assembly encoding test for AVX-512F/VL instructions in AT&T syntax. It consists of instruction examples paired with `// CHECK:` expectations for disassembly text and exact machine-code bytes, so its main role is regression coverage for LLVM’s assembler/disassembler encoding logic.

Important visible coverage includes AVX-512 EVEX-encoded forms for:
- FMA variants: `vfmsubadd213/231{ps,pd}`, `vfnmadd132/213/231{ps,pd}`, `vfnmsub132/213/231{ps,pd}`.
- Permute/select variants: `vpermi2*`, `vpermt2*`.
- Scaling/rounding: `vscalef{ps,pd}`, `vrndscale{ps,pd}`.
- Narrowing moves and signed/unsigned saturation: `vpmov*`, `vpmovs*`, `vpmovus*`.
- Conversions: `vcvtps2pd`, `vcvtpd2ps[x/y]`, `vcvtpd2udq[x/y]`, `vcvttpd2dq[x/y]`, `vcvtps2udq`, `vcvttps2dq`, `vcvtudq2{pd,ps}`, `vcvtdq2{pd,ps}`.
- Unpack operations at the end: `vunpckhps`, `vunpcklps`, `vunpckhpd`.

Key test dimensions are repeated systematically: XMM/YMM VL forms, extended registers `%xmm17`-`%xmm30` and `%ymm17`-`%ymm30`, opmask forms like `{%k1}` through `{%k7}`, zeroing `{z}`, memory operands, VSIB-like indexed addressing such as `291(%rax,%r14,8)`, broadcast forms like `{1to4}` and `{1to8}`, and compressed displacement boundary cases.

The displacement cases are especially important ABI/binary-tooling coverage. The tests check EVEX compressed disp8 limits by placing offsets at exact boundaries, for example `2032` versus `2048`, `4064` versus `4096`, `508` versus `512`, and corresponding negative boundaries. Encodings switch between compact disp8 bytes like `0x7f`/`0x80` and full 32-bit displacement encodings, verifying LLVM’s EVEX displacement scaling rules.

Dependencies are implicit in the LLVM MC test infrastructure: these `CHECK:` lines are intended for FileCheck output from LLVM assembler/disassembler tools, though the chunk does not show the file’s `RUN:` directives. The source syntax depends on LLVM’s AT&T parser accepting AVX-512 decorators, EVEX aliases such as `vcvtpd2psx`/`vcvtpd2psy`, immediates in hex source rendered as decimal in checks, and Intel EVEX encoding semantics.

Risks in maintaining this file are mostly mechanical. A one-byte CHECK drift can hide assembler, disassembler, or printer regressions. Alias tests are easy to accidentally “simplify” away, but they verify multiple accepted mnemonics map to the same encoding. The chunk begins and ends mid-file, with the final visible line cut during a `vunpckhpd` encoding, so no conclusions should be drawn about file completeness from this excerpt alone.

Study notes: read each instruction block as a matrix rather than isolated examples: register form, masked form, zero-masked form, memory form, broadcast form, and displacement-boundary form. The recurring offsets reveal the operand element width and vector length scaling used for compressed displacements. The high-numbered vector registers exercise EVEX prefix extension bits, while opmask and `{z}` variants exercise EVEX `aaa` and zeroing fields.

### Chunk 4: `chunk-a21a32d66355-00004-of-00004`

## `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-att.s`

This chunk is an LLVM MC assembler/disassembler test for AT&T-syntax AVX-512F/VL X86 encodings. It consists of assembly instructions paired with `// CHECK:` expectations for the printed instruction form and exact machine-code bytes. The visible section is a dense encoding matrix, not executable program logic.

Important instruction families covered here include unpack/shuffle/permutation operations (`vunpckhpd`, `vunpcklpd`, `vpunpckldq`, `vpunpckhdq`, `vpunpcklqdq`, `vpunpckhqdq`, `vshufps`, `vshufpd`, `vpermilps`, `vpermilpd`), insert/extract operations (`vinsertf32x4`, `vinserti32x4`, `vextractf32x4`, `vextracti32x4`), mantissa and conversion instructions (`vgetmantps`, `vgetmantpd`, `vcvtpd2dq`, `vcvtpd2ps`, `vcvttpd2udq`, `vcvtph2ps`, `vcvtps2ph`), scatter instructions (`vscatterqps`, `vscatterqpd`, `vscatterdps`, `vscatterdpd`), ternary logic (`vpternlogd`, `vpternlogq`), broadcasts (`vpbroadcastd`, `vpbroadcastq`), duplicate moves (`vmovshdup`, `vmovsldup`, `vmovddup`), and move aliases with suffixes (`vmovapd.s`, `vmovaps.s`, `vmovdqa32.s`, `vmovdqa64.s`, `vmovdqu32.s`, `vmovdqu64.s`, `vmovupd.s`, `vmovups.s`).

The key “symbols” are the instruction spellings, operands, masking modifiers, and expected encodings. The tests stress extended registers `%xmm17` through `%xmm31` and `%ymm17` through `%ymm31`, opmask registers such as `%k1` through `%k7`, zeroing forms `{z}`, broadcast memory forms such as `{1to2}`, `{1to4}`, and `{1to8}`, immediate operands like `$0xab` and `$0x7b`, and EVEX compressed displacement boundaries. Boundary offsets are especially prominent: `508/512`, `1016/1024`, `2032/2048`, `4064/4096`, and corresponding negative forms such as `-516`, `-1032`, `-2064`, and `-4128`.

Dependencies are implicit LLVM test infrastructure: the `// CHECK:` comments are intended for FileCheck-style validation against assembler/disassembler output, and the byte arrays validate the MC layer’s EVEX encoding behavior. The source depends on the X86 backend’s parser, encoder, disassembler/printer, operand-size resolution, masking support, broadcast handling, VSIB addressing for scatters, and alias handling for suffixed forms like `vcvtpd2dqx`, `vcvtpd2dqy`, `vcvtpd2psx`, and `vcvtpd2psy`.

Its integration role is ABI/binary-tooling-relevant: it guards exact instruction encodings emitted by LLVM’s MC assembler and the textual forms accepted or printed for AVX-512 VL instructions. The repeated register, memory, immediate, masked, zero-masked, broadcast, and displacement cases protect against regressions in EVEX prefix fields, ModRM/SIB selection, compressed displacement scaling, and high-register extension bits.

Risks in this file are mostly maintenance risks. The volume and repetition make copy/paste mistakes plausible, and duplicated-looking cases can hide subtle distinctions in vector width, element width, mask register, broadcast scale, or alias spelling. Some intentionally repeated cases are visible, especially for scatter forms and conversion aliases, so a reviewer should avoid assuming duplication is accidental without checking the expected encoding purpose.

Study notes: focus on the pattern rather than each line. For each instruction family, compare XMM vs YMM forms, register vs memory operands, masked vs zero-masked forms, broadcast vs full-vector memory operands, and the compressed-displacement transition points. The byte differences around the fourth EVEX byte are especially useful for understanding mask, zeroing, vector length, and broadcast bits.
