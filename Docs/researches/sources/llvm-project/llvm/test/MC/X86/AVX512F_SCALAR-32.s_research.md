# Research: sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s/chunk-ce073cf58da0-00001-of-00002_research.md` |
| 2 | 262144-290178 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s/chunk-ce073cf58da0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ce073cf58da0-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s`

This is an LLVM MC regression test for 32-bit x86 AVX-512F scalar instruction encodings. The `RUN` line assembles the file with `llvm-mc -triple i386-unknown-unknown -mcpu=skx --show-encoding` and validates printed assembly plus byte encodings with `FileCheck`.

Important configuration and syntax:
- Target is 32-bit i386 with Skylake-X (`skx`) feature availability.
- Uses AT&T syntax and EVEX-focused scalar XMM forms.
- Some instructions are prefixed with `{evex}` to force EVEX where possible; the file comments note LLVM lacks a general EVEX-forcing mechanism comparable to GAS.
- Tests cover memory operands using 32-bit addressing forms: base/index/scale, absolute displacement, positive/negative 32-bit displacements, compressed displacement-like cases such as `256(...)` and `512(...)`, and simple `(%edx)`.
- Masking and zeroing are exercised through `%k2`, `{%k2}`, and `{z}`.
- SAE/rounding forms are covered: `{sae}`, `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`.
- Immediate operands are checked for scalar immediate instructions using `$0`.

Visible instruction families include scalar double/single variants of arithmetic, compare, convert, move, FMA/FMSUB/FNMADD/FNMSUB, exponent/mantissa extraction, reciprocal/rsqrt, rounding-scale, and scaling operations: examples include `vaddsd/ss`, `vcmpeqsd/ss`, `vcomisd/ss`, `vcvtsd2ss`, `vcvtss2sd`, `vcvtsi2sd/ss`, `vcvtusi2sd/ss`, `vdivsd/ss`, `vfixupimmsd/ss`, many `vfm*` variants, `vgetexpsd/ss`, `vgetmantsd/ss`, `vmaxsd/ss`, `vminsd/ss`, `vmovsd/ss`, `vmulsd/ss`, `vrcp14sd/ss`, `vrsqrt14sd/ss`, `vrndscalesd/ss`, and `vscalefsd/ss`.

There are no labels, symbols, functions, macros, or data definitions in the visible chunk. The “API” here is the assembler parser/encoder surface: each source instruction is paired with `// CHECK:` expectations for the normalized disassembly and `encoding: [...]` byte sequence.

Integration role: this file belongs under LLVM’s `test/MC/X86` suite and guards X86 MC assembler/disassembler encoding behavior for AVX-512 scalar EVEX forms in 32-bit mode. It is especially relevant to TableGen instruction definitions, X86 operand parsing, EVEX prefix bit selection, opmask/zeroing handling, SAE/rounding bits, ModRM/SIB/displacement encoding, and immediate emission.

Risks and maintenance notes:
- The test is large and highly repetitive; small encoding-rule changes can produce broad diff churn.
- Several visible `CHECK` encoding lines intentionally or effectively match only prefixes by omitting a closing byte list/bracket, so they may be weaker than full-byte checks.
- The chunk is partial and ends mid-test at `vscalefss`; later coverage is unavailable here.
- One visible `vfnmsub231sd ... {z}` `CHECK` line appears especially truncated (`...,0xb`), which would only weakly validate the expected encoding if that is the actual source text.
- The `{evex}` comments indicate some coverage depends on assembler syntax limitations; future parser changes around EVEX forcing could affect many cases.

Study notes: read this as a generated-style encoding matrix. The key pattern is comparing unmasked EVEX, masked, masked-zero, SAE/rounding, memory, register, and immediate forms across scalar `sd`/`ss` instruction variants. For debugging failures, isolate whether the mismatch is in EVEX prefix byte selection, ModRM/SIB/displacement layout, immediate byte emission, or normalized printer syntax.

### Chunk 2: `chunk-ce073cf58da0-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-32.s`

This chunk is part of an LLVM MC assembler/disassembler regression test for 32-bit X86 AVX-512F scalar EVEX encodings. It verifies that scalar floating-point instructions assemble to exact byte encodings and print back in the expected syntax.

Important covered instructions include `vscalefss`, `vsqrtsd`, `vsqrtss`, `vsubsd`, `vsubss`, `vucomisd`, and `vucomiss`. The test exercises register and memory forms using `%xmm1`, `%edx`, `%eax`, indexed addressing, absolute displacement-like operands, positive and negative 32-bit displacements, and compact displacement cases such as `256(%edx,%eax)` for single-precision and `512(%edx,%eax)` for double-precision forms.

The main test mechanism is LLVM `FileCheck` comments: each assembly instruction is paired with `// CHECK:` expected disassembly text and `// CHECK: encoding:` expected byte sequence. EVEX prefix bytes are central here, especially changes caused by opmasking with `{%k2}`, zeroing with `{z}`, embedded rounding controls `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`, and `{sae}`. Some unmasked EVEX forms are explicitly forced with the `{evex}` prefix to disambiguate them from non-EVEX encodings.

Dependencies are the LLVM MC test pipeline and X86 backend support for AVX-512F scalar instruction parsing, encoding, and printing. The file depends on X86 AT&T syntax, EVEX prefix semantics, opmask register parsing, SAE/rounding modifier parsing, ModRM/SIB/displacement encoding, and FileCheck’s exact text matching.

Its integration role is to protect ABI/binary-tooling behavior at the byte level: assembler output, disassembler spelling, EVEX modifier handling, and 32-bit addressing encodings must remain stable. This is especially relevant for tools like `llvm-mc`, object emitters, disassemblers, and downstream consumers that rely on exact instruction encodings.

Risks visible in this chunk include high maintenance cost from many near-duplicate cases, easy copy/paste mistakes in expected bytes, and brittle exact-output checks. Two visible `encoding:` comments appear to be missing a closing `]` in the provided chunk for `vsqrtss 256(%edx,%eax)` and `vucomisd 485498096(%edx)`, though the actual instruction lines remain present. Because this is a partial chunk, it is not possible to determine whether surrounding RUN lines or FileCheck prefixes account for that.

Study notes: compare the EVEX fourth prefix byte across variants. `{%k2}` changes the mask bits, `{z}` sets the zeroing bit, and rounding/SAE variants alter EVEX immediate control bits. The memory operands are useful examples for learning how AVX-512 scalar instructions encode 32-bit addressing, including base-only, base+index, scaled index, absolute displacement, disp8*N compression, and full disp32 forms.
