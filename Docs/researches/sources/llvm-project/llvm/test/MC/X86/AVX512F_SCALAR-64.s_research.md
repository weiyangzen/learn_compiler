# Research: sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s/chunk-6f6ec2d6a998-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s/chunk-6f6ec2d6a998-00002-of-00003_research.md` |
| 3 | 524288-593147 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s/chunk-6f6ec2d6a998-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6f6ec2d6a998-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`

**Purpose:** LLVM MC regression test for x86-64 AVX512F scalar instruction assembly encodings. The `RUN` line assembles with `llvm-mc -triple x86_64-unknown-unknown -mcpu=skx --show-encoding` and validates printed mnemonics plus exact byte encodings using `FileCheck`.

**Important content:** The visible chunk covers many scalar FP instruction families in AT&T syntax: `vaddsd/ss`, `vcmpeqsd/ss`, `vcomisd/ss`, signed/unsigned scalar convert forms, truncating convert forms, `vdivsd/ss`, `vfixupimmsd/ss`, and FMA/FMSUB variants such as `vfmadd132/213/231*` and `vfmsub132/213/231*`. It systematically checks register forms, memory forms, absolute displacement `485498096`, indexed addressing, positive/negative displacements, `%xmm1` versus `%xmm15`, `%r13d/%r15`, `%k2` masks, `{z}`, `{sae}`, and rounding controls `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`.

**Dependencies/configuration:** Depends on LLVM test tools `llvm-mc` and `FileCheck`, x86 target support, and an `skx` CPU feature set. The exact encodings exercise VEX and EVEX prefix selection, mask bits, EVEX zeroing, EVEX rounding/SAE fields, immediate bytes, ModRM/SIB addressing, and compressed displacement behavior.

**Integration role:** This is a backend assembler/MC encoding contract test. It protects X86 instruction definitions, parser handling of AVX512 modifiers, EVEX/VEX encoding selection, and printed assembly normalization from regressions.

**Risks:** The file is highly repetitive and likely generated, so copy/paste or generator bugs can silently duplicate bad expectations. Exact byte checks are intentionally brittle: any valid encoding policy change must update many lines. The visible chunk ends mid-`vfmsub231ss` check, so completeness and final syntax cannot be assessed from this partial view. A visible `{evex} {evex} vcvtss2si` line may be intentional coverage or a generator artifact; this chunk alone does not establish which.

**Study notes:** Read each block as a matrix over operand width (`sd` 64-bit FP vs `ss` 32-bit FP), operand location, high/low registers, and AVX512 modifiers. The displacement choices are meaningful: `512` for double and `256` for single commonly expose compressed displacement scaling, while negative forms verify signed disp8 boundaries.

### Chunk 2: `chunk-6f6ec2d6a998-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`

This chunk is part of an LLVM MC X86 assembly/disassembly encoding test for 64-bit AVX-512 scalar instructions. It consists of instruction examples paired with `// CHECK:` expectations, verifying both printed assembly syntax and exact machine-code byte encodings.

Purpose: validate LLVM’s X86 assembler/disassembler handling of scalar AVX-512 forms, especially EVEX encodings, masking, zeroing, embedded rounding, SAE, memory operands, immediates, and legacy VEX fallbacks where applicable.

Important visible instruction families include:

- FMA/FNMADD/FNMSUB scalar forms: `vfmsub231ss`, `vfnmadd132sd/ss`, `vfnmadd213sd/ss`, `vfnmadd231sd/ss`, `vfnmsub132sd/ss`, `vfnmsub213sd/ss`, `vfnmsub231sd/ss`
- Scalar exponent/mantissa/rounding helpers: `vgetexpsd/ss`, `vgetmantsd/ss`, `vrndscalesd/ss`
- Scalar min/max/multiply/move: `vmaxsd/ss`, `vminsd/ss`, `vmulsd/ss`, `vmovsd/ss`
- Reciprocal and reciprocal-square-root estimates: `vrcp14sd/ss`, `vrsqrt14sd/ss`

Important syntax/configuration patterns:

- Mask operands: `{%k2}`
- Zeroing masks: `{z}`
- SAE and rounding controls: `{sae}`, `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`
- Immediate operands: `$0` for `vgetmant*` and `vrndscale*`
- Register coverage compares `%xmm1` and `%xmm15`, exercising both low and extended register encodings.
- Memory addressing coverage includes absolute displacement `485498096`, base `(%rdx)`, base+disp `512(%rdx)` / `256(%rdx)`, indexed forms `512(%rdx,%rax)` and scaled index forms `512(%rdx,%rax,4)`, plus negative displacements.

Dependencies and integration role: this file depends on LLVM’s MC test infrastructure and FileCheck-style `// CHECK:` directives. The visible content is test data, not executable program logic. It integrates with LLVM’s X86 backend by locking down assembler encoding and disassembler printing behavior for AVX-512F scalar instruction forms.

Encoding behavior under test:

- Unmasked legacy-capable scalar instructions often use VEX encodings such as `0xc4`/`0xc5`.
- Masked or zero-masked variants use EVEX encodings beginning with `0x62`.
- Displacement compression is visible: EVEX forms often encode `512` or `256` byte displacements as compact `0x40`/`0xc0` bytes, while VEX forms use full 32-bit displacements.
- `{z}` changes the EVEX prefix byte, commonly flipping to values like `0x8a`, `0x9a`, `0xba`, `0xda`, or `0xfa`.
- Rounding/SAE forms are register-register only in the visible examples and alter EVEX prefix bits.

Risks and maintenance notes:

- This is highly repetitive golden-output testing; small encoder changes can produce many diff lines.
- The chunk begins and ends mid-file, so file-level run lines, target triples, and complete instruction coverage are not visible.
- Some mnemonics use suffix-like assembly spellings such as `vmovsd.s` / `vmovss.s` while the CHECK output normalizes to `vmovsd` / `vmovss`; this is intentional test surface and should be preserved unless syntax rules change.
- Encoding expectations are exact byte-level ABI/tooling contracts for LLVM MC; changing them without matching backend intent risks assembler/disassembler regressions.

Study notes: read this as a matrix test. For each instruction family, compare unmasked, masked, and zero-masked encodings across `%xmm1` and `%xmm15`, register and memory operands, and displacement forms. The main lesson is how EVEX prefix fields encode AVX-512 scalar features: opmask, zeroing, embedded rounding/SAE, register extension, and compressed displacement.

### Chunk 3: `chunk-6f6ec2d6a998-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`

**Purpose:** Partial LLVM MC regression test data for 64-bit X86 scalar floating-point AVX/AVX-512 instruction assembly and encoding. The visible chunk checks that specific assembly forms print as expected and encode to exact byte sequences via `// CHECK:` and `// CHECK: encoding:` directives.

**Important symbols/configuration:** This is assembly test content, not program logic. Key tested mnemonics include `vrsqrt14ss`, `vscalefsd`, `vscalefss`, `vsqrtsd`, `vsqrtss`, `vsubsd`, `vsubss`, `vucomisd`, and `vucomiss`. The cases exercise `%xmm1` and `%xmm15`, memory operands such as `(%rdx)`, indexed addressing like `256(%rdx,%rax,4)`, absolute displacement `485498096`, opmask `%k2`, zeroing `{z}`, SAE forms, and embedded rounding controls `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`.

**Dependencies:** The visible file depends on LLVM MC-style assembler syntax and FileCheck-style expected-output comments. Exact bytes cover VEX encodings for unmasked legacy-compatible forms and EVEX encodings when AVX-512 masking, zeroing, SAE, or rounding is present.

**Integration role:** This chunk helps lock down X86 backend assembler/disassembler behavior for scalar AVX-512F encodings. It is especially relevant to EVEX prefix construction, opmask bits, zeroing bit behavior, ModRM/SIB/displacement encoding, and compressed displacement handling. Examples show EVEX compressed displacements: `vscalefsd` uses `512` / `-512` with encoded disp8 `0x40` / `0xc0`, while `vscalefss` uses `256` / `-256` similarly, matching element-size scaling.

**Risks:** The chunk is highly repetitive and mechanically structured, so copy/paste or generator mistakes could silently duplicate a wrong expected byte pattern. Because unmasked `vsqrt*`/`vsub*` forms use VEX while masked forms use EVEX, encoder changes around “prefer VEX unless AVX-512 features are needed” could break many checks. No negative/error tests are visible here, and the beginning is truncated, so RUN lines and full test context are unavailable.

**Study notes:** Read each block as a matrix over instruction, operand form, register number, mask state, and rounding/SAE state. The most useful details are not the arithmetic semantics but encoding selection: `%xmm15` forces extended register bits, `{%k2}` changes EVEX mask fields, `{z}` sets EVEX zeroing, and rounding/SAE forms require EVEX even for register operands.
