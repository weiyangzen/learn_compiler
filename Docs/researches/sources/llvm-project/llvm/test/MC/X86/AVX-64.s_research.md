# Research: sources/llvm-project/llvm/test/MC/X86/AVX-64.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX-64.s/chunk-e07037e5eb41-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX-64.s/chunk-e07037e5eb41-00002-of-00003_research.md` |
| 3 | 524288-661652 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX-64.s/chunk-e07037e5eb41-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e07037e5eb41-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`

**Purpose:** LLVM MC regression test for 64-bit x86 AVX instruction assembly encodings. It runs:

```
// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s
```

The visible chunk checks that `llvm-mc` prints expected AVX mnemonics and exact byte encodings for many operand forms.

**Important content:** The file is assembly plus `FileCheck` expectations, not implementation code. It covers many AVX instructions including arithmetic/logical ops (`vaddpd`, `vaddps`, `vand*`, `vdiv*`, `vmax*`, `vmin*`), compare/convert ops (`vcmpeq*`, `vcvt*`, `vcvtt*`), blend/dot-product/extract/insert ops, broadcasts, loads/stores, mask moves, and move variants. Tests intentionally vary:

- XMM vs YMM widths.
- Low and high registers such as `%xmm6`, `%xmm15`, `%ymm7`, `%ymm9`, `%r13d`, `%r15`.
- Memory forms: absolute displacement `485498096`, base-only `(%rdx)`, displacement `64(%rdx)`, base+index `64(%rdx,%rax)`, scaled index `±64(%rdx,%rax,4)`.
- Register-register and memory-register operand order in AT&T syntax.
- Immediate operands such as `$0`.

**Dependencies:** Depends on LLVM’s lit-style test runner, `llvm-mc`, `FileCheck`, and the X86 MC assembler/encoding tables. The target triple is fixed to `x86_64-unknown-unknown`, so encodings are specifically 64-bit mode.

**Integration role:** This file anchors binary-tooling behavior for AVX instruction encoding. It verifies VEX prefix selection, opcode bytes, ModRM/SIB/displacement encoding, register extension bits for high registers, immediate placement, and load/store operand direction. Changes to X86 instruction definitions, operand matching, register encoding, or assembler aliases can surface here as exact byte diffs.

**Risks:** The test is exact and highly repetitive, so small intentional encoding or printer changes can cause broad failures. Some visible mnemonics use suffix forms like `vcvtpd2dqx`, `vcvtpd2dqy`, `vcvtpd2psx`, and `vcvtpd2psy`, while checks may expect canonical printed mnemonics such as `vcvtpd2dq` or `vcvtpd2ps`; these alias/canonicalization cases are important and fragile. Because this is only bytes `0-262144`, the file continues beyond the visible truncated `vmovnt...` line, so conclusions should not assume complete instruction coverage.

**Study notes:** Read each block as a pattern matrix: one instruction family is tested across operand width, register number, and addressing mode. The key learning value is how AVX encodings differ between 2-byte VEX (`0xc5`) and 3-byte VEX (`0xc4`) forms, especially when high registers or extra prefix fields are required. For debugging failures, compare the expected byte list against VEX prefix fields, opcode, ModRM, SIB, displacement, and trailing immediate in that order.

### Chunk 2: `chunk-e07037e5eb41-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`

This chunk is part of an LLVM MC/X86 assembler encoding test for 64-bit AVX instructions. It is not implementation code; it is a dense assembly test corpus where each instruction is paired with `// CHECK:` expectations for the printed mnemonic/operands and exact machine-code bytes.

Important visible coverage includes many AVX/VEX-encoded scalar, packed floating-point, and integer/SIMD instructions: `vmovntpd`, `vmovntps`, `vmovq`, `vmovsd`, `vmovss`, `vmovupd`, `vmovups`, `vmulp*`, `vorp*`, `vpabs*`, `vpadd*`, `vpack*`, `vperm*`, `vpextr*`, `vpinsr*`, `vpmovsx*`, `vpmovzx*`, `vpmul*`, `vpshuf*`, `vpsll*`, and related compare/blend/string instructions. The test deliberately varies operand forms: absolute displacement `485498096`, base-only `(%rdx)`, displacement `64(%rdx)`, indexed `64(%rdx,%rax)`, scaled indexed positive/negative displacements, high registers like `%xmm15`, `%ymm9`, `%r15`, `%r13d`, and lower registers like `%xmm6`, `%ymm7`.

Dependencies are implicit LLVM test infrastructure conventions: `llvm-mc` produces assembly/disassembly and encoding output, while `FileCheck` consumes `// CHECK:` directives. The chunk depends on X86 AT&T assembly syntax and AVX/VEX encoding rules, including register extension bits, immediate operands, ModRM/SIB/displacement bytes, and VEX prefix width/vector-length fields.

Its integration role is regression protection for the X86 MC assembler/disassembler encoding tables. It checks that instruction selection and operand encoding produce stable byte sequences for AVX-64 forms, especially edge cases around high-numbered registers, memory addressing modes, immediates, and XMM/YMM width variants.

Risks are mostly maintenance and brittleness. The file is highly repetitive, so a single incorrect byte, operand order, register variant, or copied `CHECK` line can silently test the wrong thing. Because many cases differ only by VEX prefix or ModRM byte, reviews must compare both semantic instruction form and byte-level encoding. This chunk begins and ends mid-file, so surrounding `RUN:` lines, full test invocation, and complete final instruction coverage are not visible here.

Study notes: read each case as “assembler input plus expected normalized output plus exact encoding.” The most useful learning pattern is to compare pairs such as `%xmm6` vs `%xmm15`, `%ymm7` vs `%ymm9`, register vs memory operands, and immediate vs non-immediate forms to see how VEX prefix bytes, ModRM fields, SIB bytes, displacement bytes, and trailing immediates change.

### Chunk 3: `chunk-e07037e5eb41-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX-64.s`

This chunk is the final part of a large LLVM MC X86 assembler/disassembler encoding test for 64-bit AVX instructions. It consists of AT&T-syntax assembly instructions paired with `// CHECK:` expectations for the printed instruction form and exact machine-code byte encoding.

Purpose: validate that LLVM’s X86 MC layer emits the correct VEX-encoded bytes for AVX instructions across register, memory, displacement, SIB, absolute-address, immediate, XMM, and YMM operand forms.

Important visible instruction families include:

- Packed integer shifts: `vpsllw`, `vpsrad`, `vpsraw`, `vpsrld`, `vpsrldq`, `vpsrlq`, `vpsrlw`
- Packed integer subtract/saturating subtract: `vpsubb`, `vpsubd`, `vpsubq`, `vpsubsb`, `vpsubsw`, `vpsubusb`, `vpsubusw`, `vpsubw`
- Packed unpack/shuffle/xor: `vpunpck*`, `vshufpd`, `vshufps`, `vpxor`, `vxorpd`, `vxorps`
- Floating-point approximate/math/compare/test/subtract: `vrcpps`, `vrcpss`, `vrsqrtps`, `vrsqrtss`, `vsqrt*`, `vsub*`, `vucomis*`, `vtest*`, `vptest`
- Rounding and control: `vround*`, `vstmxcsr`, `vzeroall`, `vzeroupper`

Dependencies are implicit test infrastructure: the `// CHECK:` comments are intended for FileCheck-style validation of assembler output. The source itself depends on LLVM’s X86 MC assembler/parser/printer/encoder behavior, but no scripts or build rules are visible in this chunk.

Integration role: this file acts as regression coverage for LLVM’s X86 AVX encoding tables and operand matching. The repeated patterns intentionally exercise high registers such as `%xmm15` and `%ymm9`, lower registers such as `%xmm6` and `%ymm7`, VEX 2-byte versus 3-byte prefix selection, immediate operands, and several x86-64 memory addressing modes like `(%rdx)`, `64(%rdx)`, `64(%rdx,%rax)`, `±64(%rdx,%rax,4)`, and absolute `485498096`.

Risks and maintenance notes:

- Exact byte expectations are brittle by design; any legitimate encoder canonicalization change must update many adjacent checks consistently.
- This chunk starts mid-file, so test run lines, target triple, assembler options, and earlier instruction coverage are not visible.
- The dense generated-looking structure makes manual edits error-prone, especially around VEX prefix bytes, register extension bits, operand order, and immediate placement.
- `vzeroall` and `vzeroupper` are useful simple sentinels at the end because they have short fixed encodings and no operands.

Study notes: read each group as “instruction form plus canonical encoding.” The most useful learning pattern is comparing the same mnemonic across `%xmm6` versus `%xmm15`, `%ymm7` versus `%ymm9`, and memory forms, because those cases expose how VEX prefix fields and ModRM/SIB/displacement bytes change.
