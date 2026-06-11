# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s/chunk-8188c33394d9-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s/chunk-8188c33394d9-00002-of-00003_research.md` |
| 3 | 524288-717009 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s/chunk-8188c33394d9-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8188c33394d9-00001-of-00003`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s`

This chunk is the opening third of a large LLVM MC regression test for SystemZ instruction encodings. It is a lit/FileCheck assembly test for z10-and-above syntax, run as:

```sh
llvm-mc -triple s390x-linux-gnu -show-encoding %s | FileCheck %s
```

The visible code checks that valid SystemZ assembly is accepted and printed with exact encodings. It covers many instruction families from `a` through a partial `clij` block: integer add/compare/load-compare variants, floating-point add/compare/convert variants, branch and branch-register aliases, branch-and-save aliases, compare-and-branch immediate/register forms, packed decimal/string compare forms, and long-displacement/PC-relative variants.

Important test symbols and configuration include `#CHECK:` FileCheck directives, symbolic operands such as `foo`, `bar+100`, `bar@PLT`, and `frob@PLT`, placeholder encoding bytes `A`, and FileCheck label regexes like `.[[LAB:L.*]]`. The test explicitly validates relocation/fixup reporting for PC-relative operands, especially `FK_390_PC16DBL` and `FK_390_PC32DBL`, with the visible convention that fixup values include `+2`.

The operand coverage is intentionally boundary-heavy. It tests 12-bit displacements `0..4095`, signed 20-bit displacements `-524288..524287`, signed 16-bit immediates, signed 32-bit immediates via expressions like `-1 << 31`, unsigned 32-bit immediates via `(1 << 32) - 1`, and signed/unsigned byte immediates. It also checks register edge cases using `%r0`, `%r15`, `%f0`, `%f15`, and in some cases alternate bare-register syntax such as `a 0, 4095(1,15)`.

Dependencies are only the LLVM test infrastructure and the SystemZ MC assembler backend: `llvm-mc`, the `s390x-linux-gnu` triple, lit `RUN:` handling, and `FileCheck`. The file does not define executable program logic; its integration role is to lock down assembler parsing, alias lowering/printing, byte encoding, immediate range handling, address operand encoding, and relocation fixup emission for accepted SystemZ instructions.

Risks/study notes: this is a very large monolithic “good instruction” test, so failures can be noisy and order-sensitive. Many aliases intentionally produce identical encodings, so edits should preserve both canonical and alias forms. Some visible fixup expectation lines are plain comments without `CHECK:` in the long-relative compare blocks, meaning those specific fixup lines are not verified by FileCheck in this chunk. The provided chunk ends mid-`clij` coverage, so conclusions should be limited to the visible prefix rather than the full file.

### Chunk 2: `chunk-8188c33394d9-00002-of-00003`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s`

This chunk is part of a large LLVM MC SystemZ assembler “good instruction” test. It enumerates valid SystemZ assembly forms and pairs each with `#CHECK:` expectations for printed syntax, exact byte encodings, and, for PC-relative operands, relocation/fixup metadata.

Important visible coverage includes compare/load/store/arithmetic/decimal/floating/control/privileged/string instructions across many operand formats: register-register (`clr`, `cr`, `lr`, `lgr`), storage forms with 12-bit displacements (`l`, `la`, `cvb`, `mvc`), long-displacement forms with signed 20-bit ranges (`cly`, `lg`, `lay`, `llc`), immediate forms (`lhi`, `lgfi`, `iihf`, `msfi`), PC-relative long forms (`larl`, `lrl`, `lgfrl`, `llgfrl`), branch/compare forms (`clij`, `clrj`, `crj`, `clrb`, `crb`), and packed decimal/string forms (`cp`, `dp`, `mp`, `ed`, `mvc`, `mvcin`, `mvck`).

The test relies on LLVM’s MC/FileCheck infrastructure as implied by the `#CHECK:` directives. It validates exact SystemZ encoding bytes, including register nibble placement, mask/immediate fields, displacement splitting, base/index register encoding, and opcode suffix bytes. PC-relative tests expect fixups such as `FK_390_PC16DBL` and `FK_390_PC32DBL`, generally with a `+2` addend. Symbolic operands visible include `foo`, `bar+100`, `frob@PLT`, and generated local label captures like `.[[LAB:L.*]]`.

A major integration role is protecting the SystemZ assembler/disassembler instruction table and operand encoder from regressions. The chunk checks aliases and canonical spellings, for example condition-code aliases around `clij`, `clrj`, `crj`, `clrb`, and `crb`; load-immediate aliases such as `lfi` producing `iilf`, `llgfi` producing `llilf`, and `llghi` producing `llill`; and same-encoding aliases such as `me`/`mde`, `mer`/`mder`, `lrdr`/`ldxr`, and `lrer`/`ledr`.

Risks in this visible chunk are mostly test-maintenance risks. It is a very large golden-file test, so small encoding-format changes can create broad noisy diffs. Some visible fixup expectation comments lack the `#CHECK:` prefix, meaning those specific fixup lines would not be matched by FileCheck as shown. Repeated local-label regex captures are also subtle: they validate relative expressions without naming concrete labels, but can be hard to audit manually.

Study notes: focus on boundary values. The test repeatedly uses `0`, max 12-bit displacement `4095`, signed 20-bit limits `-524288` and `524287`, signed 16-bit immediates `-32768..32767`, signed 32-bit immediates `-2147483648..2147483647`, and PC-relative doubled ranges such as `-0x10000`, `0xfffe`, `-0x100000000`, and `0xfffffffe`. Register cases usually exercise low/high endpoints (`%r0`, `%r15`, `%f0`, `%f15`, `%a0`, `%a15`, `%c0`, `%c15`) plus mixed registers to catch operand-order encoding mistakes.

### Chunk 3: `chunk-8188c33394d9-00003-of-00003`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good.s`

This chunk is a large positive assembler/encoding test for the LLVM MC SystemZ backend. It consists of SystemZ assembly instructions paired with `#CHECK:` expectations that validate the printed instruction form and exact machine-code byte encoding. The visible region covers mnemonics from roughly `mvcle` through `zap`, including memory move/pack/unpack, logical operations, floating-point arithmetic, control/system instructions, shifts/rotates, stores, translation, test, and trap instructions.

Important visible test patterns:

- `#CHECK:` comments assert disassembly/encoding output, usually with byte arrays such as `# encoding: [0xe3,...]`.
- Many instructions are tested at operand boundary values:
  - 12-bit displacements: `0`, `1`, `4095`.
  - 20-bit signed displacements: `-524288`, `-1`, `0`, `1`, `524287`.
  - 8-bit immediates: `0`, `255`.
  - 16-bit immediates: `0`, `0x8000`, `0xffff`.
  - 32-bit immediates: `0`, `0xffffffff`, `(1 << 32) - 1`.
- Register encoding coverage uses low/high registers and mixed operands, e.g. `%r0`, `%r15`, `%f0`, `%f15`, `%a0`, `%a15`, `%c0`, `%c15`.
- Memory operand forms cover plain displacement, base register, index/base combinations, and length-coded storage operands such as `0(1)`, `0(256,%r1)`, `0(16,%r15)`.
- PC-relative forms such as `pfdrl`, `stgrl`, `sthrl`, and `strl` check symbolic fixups with `FK_390_PC32DBL`, including constants, labels, symbol offsets, and `@PLT`.

Dependencies are implicit test-runner dependencies: the file relies on LLVM’s MC assembler/disassembler test harness and FileCheck-style matching. The chunk itself defines no functions, macros, or reusable symbols beyond temporary FileCheck regex labels like `.[[LAB:L.*]]` and external symbol references such as `foo`, `bar+100`, and `frob@PLT`.

Its integration role is regression coverage for SystemZ instruction encoding. It exercises operand parsing, instruction aliasing/canonicalization, register-field placement, immediate range handling, displacement encoding, and relocation/fixup emission. Alias/canonicalization examples include `nop`/`nopr`, `tmh` mapping to `tmlh`, `tml` mapping to `tmll`, and `risbgz` variants.

Risks and maintenance notes:

- This file is highly table-driven in spirit but manually enumerated; small encoding-table changes can cause broad FileCheck failures.
- Whitespace is sometimes significant in expected output alignment, and some checks include tabs/spaces around mnemonics.
- Duplicate-looking cases are intentional when testing aliases or equivalent encodings.
- PC-relative checks are especially sensitive because they validate both placeholder bytes and fixup kind/value formatting.
- Since this is a positive test, it does not validate rejection of invalid operands; those would need separate negative tests.

Study notes: treat each block as one instruction-family contract. The most useful way to read it is by instruction format: RR/RRE register pairs, RX/RS memory forms, SI immediate-memory forms, SS storage-to-storage forms with encoded lengths, RXY/RSY-style signed 20-bit displacements, and RIL PC-relative forms with fixups.
