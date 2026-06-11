# Research: sources/llvm-project/llvm/test/MC/X86/avx512-att.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-att.s/chunk-435ae08fc3ef-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-att.s/chunk-435ae08fc3ef-00002-of-00003_research.md` |
| 3 | 524288-765634 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/avx512-att.s/chunk-435ae08fc3ef-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-435ae08fc3ef-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This is an LLVM MC assembler regression test for AVX-512 AT&T-syntax x86 encoding. The `RUN` line pipes the file into `llvm-mc -triple x86_64-unknown-unknown --show-encoding` and checks the printed assembly plus byte encodings with `FileCheck`.

Important coverage in this chunk includes AVX-512 ZMM/XMM/YMM instructions, mask registers, EVEX prefix behavior, memory addressing, broadcasts, rounding/SAE modifiers, and compressed displacement boundaries. The test repeatedly pairs source instructions with `// CHECK:` expectations, making each instruction both an assembly syntax case and an exact machine-code encoding case.

Notable instruction groups visible here include floating-point arithmetic (`vaddpd`, `vaddps`, `vdiv*`, `vmul*`, `vsub*`, `vsqrt*`, `vmax*`, `vmin*`), integer vector arithmetic and logic (`vpadd*`, `vpsub*`, `vpand*`, `vpor*`, `vpxor*`, `vpmul*`), comparisons (`vpcmp*`, `vpcmpeq*`, `vcmppd`, `vcmpps`), broadcasts and conversions (`vbroadcast*`, `vpbroadcast*`, `vpmovsx*`, `vpmovzx*`, `vpmov{s,u}*`), mask-register operations (`kandw`, `kandnw`, `korw`, `kxnorw`, `kxorw`, `knotw`, `kmovw`), and insert/extract/permutation cases (`vinserti32x4`, `vextracti32x4`, `vextracti64x4`, `valignq`, `vpermil*`).

The file depends on LLVM’s lit test runner conventions, `llvm-mc`, and `FileCheck`. It is not normal executable assembly; it is a declarative test input where comments are part of the verification contract. The `--show-encoding` output is the ABI/tooling-relevant artifact under test.

A major integration role is guarding X86 MC encoding tables and parser behavior for AT&T syntax. It validates high-register encodings (`%zmm16`-`%zmm31`, `%r13d`, `%r14`, etc.), mask and zeroing modifiers (`{%kN}`, `{z}`), broadcast modifiers (`{1to8}`, `{1to16}`), rounding modes (`{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`), SAE-only forms (`{sae}`), immediate operands, and both register and memory forms.

The displacement tests are especially important. Values such as `8128`/`8192`, `508`/`512`, `1016`/`1024`, `2032`/`2048`, and `4064`/`4096` check the transition between EVEX compressed 8-bit displacement and full 32-bit displacement forms for different element sizes and memory tuple types. Negative boundary pairs like `-8192`/`-8256` and `-512`/`-516` perform the same check in the negative direction.

Risks when editing this file are mostly precision risks: small syntax changes can alter parser coverage, and one byte in an expected encoding can silently change the tested EVEX prefix semantics. Some checks intentionally use broad patterns like `{{.*}}` or only match the mnemonic, while most match exact bytes; changing these affects how tightly the test constrains disassembly formatting versus encoding.

Study notes: read each block as a table-driven encoding probe. The repeated structure is usually register form, masked form, masked-zero form, memory form, indexed memory form, broadcast memory form, then compressed-displacement boundary cases. This chunk is only the first part of the file, so conclusions should stay limited to the visible AVX-512 AT&T encoding cases shown here.

### Chunk 2: `chunk-435ae08fc3ef-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This chunk is an LLVM MC assembler/disassembler regression test for AT&T-syntax x86 AVX-512 encodings. It consists of assembly instructions paired with `// CHECK:` expectations for printed instruction forms and exact byte encodings.

Purpose:
- Verifies encoding of many AVX-512 instruction families in AT&T syntax.
- Covers register, memory, indexed memory, broadcast memory, immediate, rounding, SAE, mask, and zeroing-mask forms.
- Exercises EVEX prefix behavior heavily, including high registers such as `%zmm29`, `%xmm30`, `%r13d`, `%r8`, and mask registers `%k1` through `%k7`.

Important tested instruction groups:
- Vector shifts: `vpsllvd`, `vpsllvq`, `vpsrld`, `vpsrlq`, `vpsravd`, `vpsravq`, `vpsraq`, immediate shift variants.
- Fixup/round/scale/conversion: `vfixupimm*`, `vgetexp*`, `vscalef*`, `vrndscale*`, `vcvt*`.
- Permute/shuffle: `vperm*`, `vpermi2*`, `vshuf*`, `vpshufd`.
- FMA families: `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, `vfnmsub*`, including `132`, `213`, and `231` operand-order variants.
- Compress/expand: `vcompresspd`, `vcompressps`, `vexpandpd`, `vexpandps`.
- Gather/scatter: `vpgather*`, `vgather*`, `vpscatter*`.
- Absolute value: `vpabsd`, `vpabsq`.

Configuration and dependencies:
- Depends on LLVM’s MC test pipeline and FileCheck-style `// CHECK:` comments.
- The exact RUN lines are not visible in this chunk, but the visible syntax is intended for a tool that emits instruction text and `encoding: [...]` byte lists.
- Test data depends on X86 AVX-512 instruction definitions, AT&T parser rules, EVEX encoding logic, displacement compression, and formatter behavior.

Integration role:
- Acts as a low-level ABI/binary-tooling regression test: any change to assembler parsing, instruction selection, EVEX prefix construction, ModRM/SIB emission, displacement compression, or disassembler printing can fail these checks.
- Particularly important for preserving byte-exact machine-code output for AVX-512 forms.

Notable coverage patterns:
- Repeated boundary checks for compressed displacement:
  - Full zmm memory vectors often use `8128`, `8192`, `-8192`, `-8256`.
  - Broadcast or narrower element forms use limits such as `508/512`, `1016/1024`, or `4064/4096`.
- Tests compare compressed 8-bit displacement encodings against fallback 32-bit displacement encodings.
- Masking is tested with `{%kN}` and zeroing with `{z}`.
- Rounding/exception controls include `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}`.
- Some instructions intentionally test aliases or width suffixes, e.g. `vcvtsi2sd` vs `vcvtsi2sdl`, `vcvtusi2ss` vs `vcvtusi2ssl`.

Risks and maintenance notes:
- This file is large and highly repetitive; manual edits are error-prone because operands, printed checks, and byte encodings must stay synchronized.
- Small EVEX bit changes can affect mask, zeroing, broadcast, rounding, vector length, or register-extension fields.
- The chunk starts and ends mid-file, so surrounding test directives and final instruction completion are not visible.
- Duplicate-looking scatter checks are visible; they may be intentional coverage but should be handled carefully before deduplication.

Study notes:
- Read each block as: expected assembly print, expected encoding bytes, then source assembly.
- The displacement-boundary cases are useful examples for learning AVX-512 compressed displacement scaling.
- The FMA blocks are good references for how operand-order mnemonics map to different opcodes while keeping similar operand shapes.

### Chunk 3: `chunk-435ae08fc3ef-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/X86/avx512-att.s`

This chunk is an LLVM MC X86 assembler test in AT&T syntax. It verifies AVX-512 and related EVEX/VEX instruction parsing, canonical disassembly text, and exact machine-code encodings through `// CHECK:` expectations paired with assembly input lines.

Important covered instruction families include scalar FMA variants (`vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`), unpack/shuffle/permute operations, scalar/vector conversions, gather/scatter-like memory forms, mask-register ops (`kunpckbw`, `kortestw`), broadcasts, move forms, comparisons, reciprocal/sqrt approximations, ternary logic, and half-precision conversions.

The main “symbols” are not program symbols but test patterns:
- `// CHECK:` lines assert normalized instruction spelling and byte encodings.
- `%xmmN`, `%ymmN`, `%zmmN` exercise low and high vector registers, including `%xmm16+`/`%zmm31`.
- `%kN` masks test writemask encoding and `{z}` zeroing.
- `{rn-sae}`, `{ru-sae}`, `{rd-sae}`, `{rz-sae}`, and `{sae}` test EVEX rounding/suppress-all-exceptions bits.
- Memory operands like `508/512`, `1016/1024`, `8128/8192`, and negative counterparts test compressed displacement boundaries.
- Broadcast forms such as `{1to16}` and `{1to8}` test EVEX broadcast encoding.

Dependencies are the LLVM test harness conventions: this file is meant to be run by lit/FileCheck with LLVM MC/disassembler tooling configured elsewhere in the test file. This chunk itself only shows check directives and assembly statements, not the `RUN:` lines.

Integration role: it is a regression test for X86 AVX-512 assembler/disassembler behavior. It protects instruction table definitions, parser aliases, EVEX prefix construction, masking semantics, immediate placement, displacement compression, high-register encoding, and AT&T syntax normalization.

Risks and sharp edges:
- Several duplicate test cases appear intentional or legacy, especially repeated scatter and `vmovd`/`vmovq` forms.
- Some inputs use alias suffixes such as `vmovsd.s`, `vmovss.s`, `vmovapd.s`, and conversion suffixes like `vcvttsd2siq`; checks assert canonical forms without the suffix.
- One visible `CHECK` line for `vcmplepd -1024...` appears to have a malformed encoding bracket/comment text, which may be tolerated only if FileCheck pattern matching still works as intended.
- Whitespace varies heavily; tests may rely on FileCheck substrings rather than strict formatting.
- The chunk starts mid-file, so global target options and run commands are not visible here.

Study notes: this is useful for learning how LLVM validates x86 instruction encodings. The repeated boundary offsets show EVEX compressed displacement scaling by element or vector width. Compare scalar `ss/sd` offsets like `508/512` and `1016/1024` with packed `zmm` offsets like `8128/8192`, and broadcast offsets like `508/512 {1to16}` or `1016/1024 {1to8}`.
