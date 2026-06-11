# Research: sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s/chunk-c6565d3dd8d4-00001-of-00002_research.md` |
| 2 | 262144-378217 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s/chunk-c6565d3dd8d4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c6565d3dd8d4-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s`

**Purpose:** This is an LLVM MC assembler regression test for 64-bit x86 AT&T syntax encodings of AVX-512BW + VL instructions. The visible chunk checks that `llvm-mc` emits the expected disassembly text and exact EVEX byte encodings for many XMM/YMM forms.

**Test configuration:** The file is driven by:

```
// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s
```

It depends on LLVM’s test tooling: `llvm-mc` for assembly/encoding and `FileCheck` for validating output. The target triple is fixed to `x86_64-unknown-unknown`.

**Important covered instruction families:** The chunk exercises many AVX-512BW/VL integer vector instructions, including `vpaddb`, `vpaddw`, `vpsubb`, `vpsubw`, saturated add/sub variants, `vpcmpeq*`, `vpcmpgt*`, `vpcmp*`, `vpmax*`, `vpmin*`, `vpmov*`, `vmovdqu8/16`, shifts, packs, shuffles, averages, and ternary-style permutes such as `vpermi2w` / `vpermt2w`.

**Encoding coverage:** The cases deliberately vary high registers (`%xmm17`-`%xmm30`, `%ymm17`-`%ymm30`), mask registers (`{%k1}` through `{%k7}`), zeroing (`{z}`), register/register operands, memory operands, stores, immediates, and broadcast forms like `{1to4}` / `{1to8}`. This stresses EVEX prefix fields, mask bits, vector length bits, opcode maps, ModRM/SIB encoding, immediate placement, and compressed displacement scaling.

**Memory displacement checks:** Many patterns test displacement boundary behavior, especially compressed disp8 limits versus full disp32 fallback. Examples include XMM-sized boundaries such as `2032`, `2048`, `-2048`, `-2064`, YMM-sized boundaries such as `4064`, `4096`, `-4096`, `-4128`, and narrower conversion/broadcast cases like `1016`, `1024`, `508`, `512`, `-512`, `-516`.

**Integration role:** This file protects LLVM’s X86 assembler encoder and printer against regressions in AVX-512BW/VL instruction definitions. Since checks assert exact bytes, failures point to changes in encoding tables, operand parsing, EVEX prefix generation, displacement compression logic, or printed assembly normalization.

**Risks / maintenance notes:** The test is highly mechanical and large, so copy/paste errors are plausible. It also includes formatting variants such as immediates written as decimal and hex (`$171` vs `$0xab`) and operand spacing differences like `vpshufhw $0x7b,(%rcx), %xmm22`; these are useful parser coverage but can make visual review harder. The provided chunk ends mid-check at `// CHECK:  e`, so analysis is limited to the visible partial file.

### Chunk 2: `chunk-c6565d3dd8d4-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/avx512bw_vl-64-att.s`

Purpose: this chunk is an LLVM MC assembler/disassembler regression test for 64-bit AT&T syntax encodings of AVX-512BW/VL X86 instructions. Each test case pairs an assembly instruction with `// CHECK:` expectations for the printed mnemonic/operands and exact machine-code bytes.

Important visible coverage includes:
- Narrowing/move forms: `vpmovwb`, `vpmovswb`, `vpmovuswb`.
- Word/byte arithmetic and unpacking: `vpmulhuw`, `vpmulhw`, `vpmulhrsw`, `vpmaddubsw`, `vpmaddwd`, `vpunpcklbw`, `vpunpckhbw`, `vpunpcklwd`, `vpunpckhwd`.
- Mask-producing tests: `vptestnmw`, `vptestnmb`, including destination `%k` registers and optional merge masks.
- Immediate forms: `vpalignr`, `vdbpsadbw`, `vpslldq`, `vpsrldq`, using decimal and hex immediates such as `$171`, `$123`, `$0xab`, `$0x7b`.
- Broadcast and move aliases/forms: `vpbroadcastb`, `vpbroadcastw`, `vmovdqu16.s`, `vmovdqu8.s`.

Configuration/syntax details visible:
- AT&T operand order is used.
- EVEX masking is tested with `{%kN}` and zeroing `{z}` where applicable.
- Extended vector registers `%xmm17`-`%xmm30` and `%ymm17`-`%ymm30` exercise EVEX high-register encoding fields.
- Memory operands cover base-only `(%rcx)`, SIB addressing like `291(%rax,%r14,8)` / `4660(%rax,%r14,8)`, and signed displacements.
- Displacement-boundary cases are central: e.g. `1016/1024`, `2032/2048`, `4064/4096`, negative counterparts, plus broadcast-specific compressed-displacement boundaries such as `127/128` and `254/256`.

Dependencies/integration role: this is not executable program logic; it is test input for LLVM’s MC layer, normally validated by FileCheck-style `// CHECK:` lines against assembler output/disassembly and emitted encodings. It protects X86 instruction tables, EVEX prefix construction, ModRM/SIB generation, immediate placement, mask bit encoding, and compressed displacement scaling.

Risks:
- Because expected encodings are literal byte arrays, small instruction-table changes can produce noisy failures but are useful for catching ABI/binary-tooling regressions.
- The chunk starts mid-check line (`ncoding:`), so the first visible test is incomplete in this partial view.
- Repeated instruction families make copy/paste errors plausible: wrong mask byte, displacement scale, register extension bit, or immediate byte would silently weaken coverage if CHECK and input were both changed incorrectly.

Study notes:
- Compare paired boundary operands to understand EVEX compressed displacement behavior: values at the scaled disp8 limit use one-byte displacement; just beyond require full 32-bit displacement.
- The `.s` suffix on `vmovdqu16.s` / `vmovdqu8.s` appears in source input while CHECK expects canonical `vmovdqu16` / `vmovdqu8`, so this also tests parser alias/canonicalization behavior.
- Immediate instructions place the immediate byte after ModRM/SIB/displacement bytes, visible in `vpalignr`, `vdbpsadbw`, and dq-shift cases.
