# Research: sources/llvm-project/llvm/test/MC/X86/avx512-intel.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`
Chunk count: 7

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00001-of-00007_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00002-of-00007_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00003-of-00007_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00004-of-00007_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00005-of-00007_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00006-of-00007_research.md` |
| 7 | 1572864-1602767 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-intel.s/chunk-30bd2abd2529-00007-of-00007_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-30bd2abd2529-00001-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

**Purpose:** Partial LLVM MC regression test for Intel-syntax x86-64 AVX-512 assembly encoding and printed assembly normalization. The `RUN` line invokes `llvm-mc` with `-triple x86_64-unknown-unknown`, `-x86-asm-syntax=intel`, `-output-asm-variant=1`, and `--show-encoding`, then validates output with `FileCheck`.

**Important symbols/configuration:** This is not program code; the key “symbols” are instruction forms and `// CHECK:` expectations. The chunk covers many EVEX/VEX encoded floating-point and vector instructions, including `vadd*`, `vcmp*`, `vfixupimm*`, `vmovss/vmovsd`, `vbroadcast*`, `vcompress*`, `vexpand*`, `vextract*`, conversion instructions, `vdiv*`, and extensive FMA families such as `vfmadd*`, `vfmsub*`, `vfnmadd*`, and mixed add/sub variants. It tests masking `{kN}`, zeroing `{z}`, SAE and rounding controls like `{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, immediates in decimal and hex, high registers, memory operands, broadcasts `{1to8}` / `{1to16}`, and EVEX compressed displacement boundaries.

**Dependencies:** Depends on LLVM test infrastructure, specifically `llvm-mc` and `FileCheck`. The expected encodings depend on the X86 MC assembler, Intel syntax parser/printer, EVEX/VEX encoder, register encoding, memory operand lowering, immediate parsing, and disassembler-style assembly output formatting from `--show-encoding`.

**Integration role:** This file protects LLVM’s X86 MC layer against regressions in AVX-512 parsing and byte emission. It is ABI/binary-tooling relevant because each `CHECK: encoding:` line pins exact machine-code bytes for assembler output, including subtle EVEX prefix bits for masks, high registers, broadcast, SAE/rounding, and compressed displacement scaling.

**Risks:** The test is highly repetitive and brittle by design: formatting changes in MC output or intentional encoder canonicalization changes can require broad updates. Some visible cases compare VEX and EVEX forms for related scalar instructions, so accidental prefix selection changes are likely to fail this test. The chunk ends mid-line at `// CHECK: vfnma`, so this is only a partial view and later coverage cannot be assessed here.

**Study notes:** Pay attention to displacement thresholds: full zmm memory uses limits such as `8128/8192` and `-8192/-8256`, while broadcast/scalar element sizes use smaller scaled limits such as `508/512`, `1016/1024`, `2032/2048`, and `4064/4096`. Also note operand-order and modifier-order normalization: examples include `{z} {k5}` being checked as `{k5} {z}`, and hex immediates like `0xab` being printed as decimal `171`.

### Chunk 2: `chunk-30bd2abd2529-00002-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

This chunk is part of an LLVM MC X86 assembly encoding test in Intel syntax. The visible content is a long sequence of AVX/AVX-512 instructions paired with `// CHECK:` expectations for canonical printed assembly and exact machine-code bytes.

Important coverage includes AVX-512 forms for fused negative multiply-subtract (`vfnmsub*`), exponent/mantissa extraction (`vgetexp*`, `vgetmant*`), insert/permute/shuffle operations, vector moves, broadcasts, compares, blends, compress/expand, min/max, multiply, logical ops, and shifts. It exercises ZMM/YMM/XMM registers, high numbered registers (`xmm26`, `zmm30`, etc.), opmask registers (`{k1}` through `{k7}`), zeroing (`{z}`), SAE/rounding decorators (`{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), immediate operands, broadcast memory forms (`{1to8}`, `{1to16}`), and Intel memory syntax.

The most important test pattern is exact encoding validation. Many memory operands sit on compressed-displacement boundaries: full `zmmword` at `+8128/+8192/-8192/-8256`, `qword {1to8}` or scalar qword at `+1016/+1024/-1024/-1032`, `dword {1to16}` or scalar dword at `+508/+512/-512/-516`, `xmmword` at `+2032/+2048/-2048/-2064`, and `ymmword` at `+4064/+4096/-4096/-4128`. These distinguish EVEX disp8*N encodings from full 32-bit displacement encodings.

Dependencies are the LLVM MC X86 assembler/disassembler behavior and FileCheck-style `// CHECK:` assertions. The run lines and target feature setup are not visible in this chunk, so the exact invocation is unavailable here.

Integration role: this file guards the X86 backend’s Intel-syntax parser, printer, and encoder for AVX-512 instruction forms. It also checks encoding selection between EVEX and older VEX forms where both appear visible, for example unmasked `vmaxss`, `vmovss`, `vmulsd`, and some stores using VEX encodings while masked/high-register forms require EVEX.

Risks: the file is highly sensitive to formatting and byte-level encoding changes. Small parser/printer changes can break CHECK lines even if semantics are unchanged. Because this chunk starts and ends mid-file, surrounding RUN directives and complete instruction coverage cannot be assessed. Study this as an encoding matrix: for each mnemonic, compare register form, masked form, zeroing form, rounding/SAE form, memory form, broadcast form, and displacement boundary cases.

### Chunk 3: `chunk-30bd2abd2529-00003-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

This chunk is a partial view of a large LLVM MC assembler/disassembler regression test for AVX-512 Intel-syntax X86 instructions. It consists of assembly instructions paired with `// CHECK:` expectations for the canonical printed instruction and exact byte encoding. The visible content starts mid-file and ends mid-check, so top-level `RUN:` lines and file-wide setup are not visible here.

Important visible coverage includes AVX-512 vector shifts/rotates, arithmetic, compares, shuffles, permutations, conversions, reciprocal/sqrt/round/scale/fixup instructions, mask-register operations, compress/move/extract/narrowing stores, and unsigned conversion forms. Examples include `vpsrlvq`, `vpsrld/q`, `vpsubd/q`, `vptestmd/mq`, `vpxord/q`, `vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vsub*`, `vucomis*`, `vpternlog*`, `vperm*`, `vprol*`, `vpror*`, `vrndscale*`, `vfixupimm*`, `vcvt*usi*`, `vcvttp*2udq`, `kandw`, `kmovw`, and multiple `vmov*` store forms.

The important “symbols” are not program symbols but instruction forms and assembler features being asserted:

- EVEX mask operands such as `{k1}` through `{k7}`.
- Zeroing modifiers `{z}`.
- SAE and rounding modifiers such as `{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`.
- Broadcast memory forms like `dword ptr [rcx]{1to16}` and `qword ptr [rcx]{1to8}`.
- High register encoding coverage using `zmm16`-`zmm30`, `xmm20+`, `r8`, `r13d`, etc.
- Displacement boundary cases for compressed EVEX disp8 scaling, for example `+8128` vs `+8192`, `-8192` vs `-8256`, `+1016` vs `+1024`, `+508` vs `+512`, and extraction/narrowing-specific limits like `+2032/+2048` and `+4064/+4096`.
- Intel memory syntax with explicit sizes: `zmmword ptr`, `ymmword ptr`, `xmmword ptr`, `qword ptr`, `dword ptr`, `word ptr`.

Dependencies are implicit in the visible test format: LLVM’s MC X86 assembler/disassembler and FileCheck-style matching. The exact checked encodings make this ABI/binary-tooling-relevant: any change to operand parsing, EVEX prefix bit selection, ModRM/SIB construction, displacement compression, immediate placement, mask encoding, or canonical printing can break this file.

Integration role: this file acts as a dense conformance fixture for X86 AVX-512 Intel-syntax assembly. It protects both accepted syntax and binary encodings across many instruction families, especially edge cases where EVEX prefix fields and compressed displacements are easy to regress.

Risks and maintenance notes:

- The file is highly mechanical; manual edits are error-prone because instruction text, check text, and byte encoding must stay synchronized.
- Boundary displacement cases are intentional and should not be “simplified”; they distinguish compressed disp8 encodings from full disp32 encodings.
- Similar-looking instructions differ by element width, memory broadcast scale, opcode byte, EVEX `W` bit, or prefix fields, so copy/paste changes can silently test the wrong encoding.
- Some forms use VEX encodings when no AVX-512-only modifier is present, while masked/SAE/high-register forms use EVEX; this mixed coverage is important.
- Because this chunk begins and ends mid-file, do not assume complete instruction-family coverage from this excerpt alone.

### Chunk 4: `chunk-30bd2abd2529-00004-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

This chunk is a generated-style LLVM MC regression test for Intel-syntax AVX-512 X86 instruction encoding. It pairs assembly instructions with `// CHECK:` expectations for the printed instruction form and exact byte encoding, validating assembler/disassembler behavior for EVEX, VEX, mask, broadcast, rounding, SAE, and displacement forms.

Important visible instruction families include `vcvttss2usi`, `vpermi2*`, `vadd*`, `valignd`, `vblendm*`, `vbroadcast*`, `vcmp*`, `vcomis*`, `vcompress*`, `vcvt*`, `vdiv*`, `vexpand*`, `vextract*`, and extensive FMA variants such as `vfmadd*`, `vfmsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*`. Operands deliberately cover low and high architectural registers (`xmm/zmm0-31`, `r8`, `r13d`, `k1-k7`) to exercise EVEX prefix extension bits.

The main configuration is encoded in the test data itself: Intel memory syntax, opmask modifiers (`{kN}`), zeroing (`{z}`), SAE and rounding controls (`{sae}`, `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), broadcast memory forms (`{1to8}`, `{1to16}`), immediates (`123`, `171`), and displacement boundary cases. The repeated offsets such as `508/512`, `1016/1024`, `4064/4096`, and `8128/8192` test EVEX compressed 8-bit displacement limits versus full 32-bit displacement encodings.

Dependencies are the LLVM MC X86 assembler/disassembler and FileCheck-style matching implied by the `// CHECK:` comments. The file integrates as an ABI/binary-tooling regression fixture: it ensures LLVM emits stable machine-code bytes for AVX-512 Intel syntax and prints canonical forms for instructions with complex EVEX modifiers.

Key risks are high maintenance cost and brittleness. A one-byte EVEX prefix change can indicate a real encoder regression, but generated expectations make accidental mass updates dangerous. The chunk is partial: it starts mid-test and ends in a truncated `vfnmsub132ps` case, so file-level run lines, feature flags, and full instruction coverage are not visible here.

Study notes: focus on the correspondence between modifiers and EVEX prefix bytes. The fourth EVEX byte changes predictably for masking, zeroing, rounding, SAE, and broadcast. The displacement tests are especially useful for understanding compressed displacement scaling by element or vector size.

### Chunk 5: `chunk-30bd2abd2529-00005-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

This chunk is a large Intel-syntax LLVM MC regression test for X86 AVX-512 instruction encoding. It consists of assembly instructions paired with `// CHECK:` expectations for disassembly text and exact emitted bytes, likely consumed by LLVM’s `FileCheck` in the broader test file.

Purpose: verify assembler/disassembler handling for many AVX-512 forms, especially EVEX encodings, high registers, opmasking, zeroing, SAE/rounding controls, broadcasts, immediates, and memory displacement compression boundaries.

Important instruction families visible include:

- FMA negative subtract forms: `vfnmsub132*`, `vfnmsub213*`, `vfnmsub231*`
- FP exponent/mantissa: `vgetexp*`, `vgetmant*`
- Insert/permutation/shuffle: `vinsertf32x4`, `vinsertf64x4`, `vinserti32x4`, `vinserti64x4`, `vinsertps`, `vpermd`, `vpermil*`, `vpermpd`, `vpermps`, `vpermq`, `vpshufd`
- FP min/max/mul: `vmax*`, `vmin*`, `vmul*`
- Moves and broadcasts: `vmov*`, `vpbroadcastd`, `vpbroadcastq`
- Integer compare/blend/compress/expand: `vpcmp*`, `vpcmpeq*`, `vpcmpgt*`, `vpblendm*`, `vpcompressd`, `vpexpand*`
- Integer arithmetic/logic/min/max/shift: `vpabs*`, `vpadd*`, `vpand*`, `vpandn*`, `vpmax*`, `vpmin*`, `vpmul*`, `vpor*`, `vpsll*`, `vpsra*`, `vpsrl*`

Key configurations tested:

- Register widths: `xmm`, `ymm`, `zmm`, plus `k` mask registers.
- Extended registers: high-numbered vector registers such as `xmm28`, `zmm29`, `zmm30`, and GPRs like `r8`, `r13d`.
- Masking forms: `{kN}` and `{kN} {z}`.
- Floating-point controls: `{sae}` and rounding variants `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`.
- Broadcast memory operands: `{1to8}` for qword lanes and `{1to16}` for dword lanes.
- Immediate operands: common values `171` / `0xab` and `123` / `0x7b`.
- Memory addressing forms: `[rcx]`, `[rax + 8*r14 + 4660]`, and positive/negative displacement cases.

Dependencies and integration role: this file depends on LLVM’s MC assembler/disassembler and test harness conventions, with `CHECK` comments defining expected output. It is ABI/binary-tooling-relevant because each case fixes exact machine-code bytes for X86 instruction encodings.

Risks: the test is highly sensitive to formatting and byte-level encoding changes. Accidental edits to operand order, mask placement, immediate spelling, displacement values, or expected byte arrays can create false regressions. The chunk begins and ends mid-file, so surrounding RUN lines, target features, and full test scope are not visible here.

Study notes: many displacement tests target EVEX compressed displacement boundaries, such as `508/512`, `1016/1024`, `2032/2048`, `4064/4096`, and `8128/8192`, plus corresponding negative limits. These are useful examples for understanding how LLVM encodes memory operands differently depending on element size, vector width, and broadcast mode.

### Chunk 6: `chunk-30bd2abd2529-00006-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s` (chunk)

This chunk is a golden-encoding regression test for LLVM’s X86 MC assembler in Intel syntax, focused on AVX-512/EVEX forms. Each instruction is written once in source form and paired with `// CHECK:` lines that assert the normalized disassembly text and exact emitted bytes.

Important visible coverage:
- EVEX feature combinations: opmask registers `k1`-`k7`, zero-masking `{z}`, broadcast memory forms like `{1to8}` / `{1to16}`, SAE/rounding decorators like `{sae}` and `{rn-sae}` / `{ru-sae}` / `{rd-sae}` / `{rz-sae}`, and immediate controls.
- Addressing/disp boundary cases: many instructions test compressed-disp edges and overflow fallbacks, e.g. `+8128/+8192`, `-8192/-8256`, `+1016/+1024`, `-1024/-1032`, `+508/+512`, `-512/-516`, plus scaled-index forms like `[rax + 8*r14 + 4660]`.
- Broad instruction families: arithmetic/logical (`vpsub*`, `vpxor*`, `vsub*`), compare/test (`vptestm*`, `vucomis*`), shifts/rotates (`vpsll*`, `vpsra*`, `vprol*`, `vpror*`), permute/shuffle/unpack (`vshuf*`, `vperm*`, `vpermt2*`, `vunpck*`, `valignq`), transcendental/rounding/fixup (`vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vrndscale*`, `vscalef*`, `vfixupimm*`), conversions (`vcvt*usi*`, `vcvtt*2usi`, `vcvtt*2udq`), compress/extract/moves, and mask-register ops (`kandw`, `kmovw`, `kshift*`, etc.).
- Narrowing move/store encodings: extensive `vpmov*` coverage checks both register-destination and memory-store forms across byte/word/dword/qword truncating, signed-saturating, and unsigned-saturating variants.

Dependencies and integration role:
- The visible test format depends on LLVM’s MC test harness conventions: assembly input plus `FileCheck`-style comments. Even though RUN lines are not in this chunk, the chunk clearly serves as an encoder/disassembler regression oracle for `llvm-mc`/X86 backend behavior.
- It exercises ABI/binary-tooling-relevant behavior directly: exact opcode bytes, EVEX prefix bits, masking/broadcast semantics, and displacement encoding choices.

Risks:
- The file is highly repetitive and therefore prone to copy/paste mistakes where mnemonic, operand form, and byte string drift out of sync.
- Because this chunk is almost entirely positive golden tests, failures may be hard to localize to parser vs encoder vs pretty-printer without companion negative tests or generator tooling.
- The chunk begins with a broken-looking `ECK:` fragment, which is likely chunk truncation rather than source content, but it is a reminder that line-local context matters when auditing these tests.

Study notes:
- Read these cases as an EVEX encoding matrix: same mnemonic repeated across masking, broadcast, register-vs-memory, and boundary displacement forms.
- The displacement pairs are especially valuable because they reveal when LLVM expects compressed displacement versus full displacement encoding.
- The mask-register instructions near the end are a separate non-EVEX sub-area and help show that this file mixes AVX-512 vector forms with AVX-512 predicate-register ISA coverage in one Intel-syntax test surface.

### Chunk 7: `chunk-30bd2abd2529-00007-of-00007`

## `sources/llvm-project/llvm/test/MC/X86/avx512-intel.s`

**Purpose:** Partial LLVM MC regression test for AVX-512 Intel-syntax X86 assembly encoding. The visible chunk pairs Intel assembly inputs with `// CHECK:` expectations for normalized disassembly text and exact encoded byte sequences.

**Important coverage:**
- `vpermi2q`, `vpermi2ps`, `vpermi2pd` with:
  - high ZMM registers,
  - opmask forms like `{k2}`, `{k5}`,
  - zeroing forms `{z}`,
  - register and memory operands,
  - broadcast memory operands `{1to8}` / `{1to16}`.
- Gather instructions:
  - `vgatherdpd`, `vgatherdps`, `vgatherqpd`, `vgatherqps`
  - `vpgatherdd`, `vpgatherdq`, `vpgatherqd`, `vpgatherqq`
- Scatter instructions:
  - `vpscatterdd`, `vpscatterdq`, `vpscatterqd`, `vpscatterqq`
  - `vscatterdpd`, `vscatterdps`, `vscatterqpd`, `vscatterqps`
- Addressing forms using base + vector index + scale + displacement, including high registers such as `r14`, `r9`, `zmm16+`, `ymm24+`.
- Boundary displacement cases validating compressed EVEX displacement behavior, e.g. `8128` vs `8192`, `-8192` vs `-8256`, and broadcast-scaled limits like `508`/`512`, `1016`/`1024`.

**Dependencies and integration role:** This is test data for LLVM’s MC layer. The visible `CHECK` directives imply FileCheck-style validation of assembler output. It exercises X86 Intel syntax parsing, AVX-512 EVEX prefix generation, opmask encoding, broadcast encoding, register extension bits, SIB addressing with vector indexes, and displacement-size selection.

**Risks / fragility:**
- Exact byte checks are intentionally brittle: any encoding or printer change will fail the test.
- Many cases are mechanically similar, so copy/paste mistakes are possible.
- Several scatter cases appear duplicated with identical input and expected encoding; this may be deliberate coverage from generation, but it increases maintenance noise.
- The chunk begins mid-case, so the first visible `vpermi2d` expectation is incomplete in this partial view.

**Study notes:** This chunk is useful for learning how LLVM validates AVX-512 EVEX encodings: compare the EVEX prefix bytes as masks, zeroing, high registers, broadcasts, and displacement compression change. The gather/scatter cases are especially relevant for understanding vector-index memory operands in Intel syntax.
