# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s/chunk-c02e9de28d40-00001-of-00002_research.md` |
| 2 | 262144-342033 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s/chunk-c02e9de28d40-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c02e9de28d40-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s`

This chunk is an LLVM MC regression test for valid IBM SystemZ z13/arch11 instruction assembly and encoding. It runs `llvm-mc` twice, once with `-mcpu=z13` and once with `-mcpu=arch11`, using `-triple s390x-linux-gnu -show-encoding`, then checks the printed assembly and exact bytes with `FileCheck`.

Important visible coverage includes scalar z13 instructions and a large set of vector facility mnemonics. Early scalar coverage tests `cdpt`, `cpdt`, `cpxt`, `cxpt`, `lcbb`, `llzrgf`, `lzrf`, `lzrg`, `ppno`, and conditional load/store forms such as `lochi`, `locghi`, `lochhi`, `locfh`, `locfhr`, and `stocfh`. The vector coverage is extensive: arithmetic and carry forms (`va`, `vab`, `vac`, `vacc`, `vavgl`, etc.), comparisons (`vceq`, `vch`, `vchl`), conversion/FP instructions (`vcdg`, `vcgd`, `vfa`, `vfce`, `vfch`, `vfche`, `vfd`, `vfi`), element/load/store and lane operations (`vl`, `vlbb`, `vleb`, `vlef`, `vleg`, `vleh`, `vlgv`, `vlvg`, `vlvgp`), shifts/rotates (`vesl`, `vesrl`, `vesra`, `verll`, and vector variants), masks/permutation/logical ops (`vgbm`, `vgm`, `vperm`, `vn`, `vnc`, `vno`, `vo`, `vone`), and multiply/pack families (`vgfm`, `vgfma`, `vma*`, `vm*`, `vpk*`). The chunk ends mid-test while checking `vpksh`.

The key “symbols” are assembler mnemonics, register names, operand forms, and `#CHECK:` expectations. The file stresses edge encodings: low/high vector registers `%v0`, `%v15`, `%v31`; general registers `%r0`, `%r15`; floating registers `%f0`, `%f13`, `%f15`; signed displacement bounds like `-524288` and `524287`; 12-bit displacement `4095`; immediates such as `0`, `15`, `255`, `32767`, `65535`; hex immediates like `0x79`, `0xffff`, `0x1234`; and alternative operand syntaxes such as omitted registers, numeric register aliases, and memory forms like `0(%r15,%r1)`, `0(%v0,%r1)`, and `0(15,1)`.

Its dependencies are LLVM’s lit test runner conventions, `llvm-mc`, `FileCheck`, and the SystemZ assembler/disassembler/encoding tables that decide accepted mnemonics, aliases, operand parsing, and emitted bytes. It integrates as a target-specific MC test: failures indicate parser, alias selection, feature gating, or encoding regressions for z13/arch11 instructions.

Risks are mainly maintenance risks. The file is very large and repetitive, so copy/paste mistakes in expected bytes or mnemonic aliases are easy to miss. Some aliases intentionally produce identical encodings, and several alternate syntaxes are expected to canonicalize to the same checked spelling; changing printer canonicalization can break this test even if machine code remains correct. Because this is only the first chunk, later instructions and file termination are not visible, so coverage completeness cannot be judged from this view alone.

Study notes: read each instruction family as an encoding template test rather than executable assembly. The recurring byte changes show where operands are packed: vector high-register bits commonly affect byte 4, element size often appears as `0x00/0x10/0x20/0x30/0x40`, and condition or mode immediates often occupy high nibbles in bytes 3 or 4. The aliases are especially useful for learning how LLVM canonicalizes SystemZ vector mnemonics and operand defaults.

### Chunk 2: `chunk-c02e9de28d40-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-good-z13.s`

Partial view of an LLVM MC assembler/disassembler regression test for SystemZ z13 vector and vector-floating-point instructions. The visible code is assembly plus `#CHECK:` expectations that pin each accepted instruction spelling to exact 6-byte encodings.

**Purpose:** verifies “good” z13 instruction forms for many `v*` and `w*` mnemonics, especially operand encoding boundaries: vector registers `%v0`, `%v15`, `%v31`; FP register aliases `%f0`, `%f15`; GPR address registers `%r1`, `%r15`; immediates at min/max or representative values; and memory displacements up to `4095`.

**Important symbols/configuration:** there are no functions or data symbols in this chunk. The important test artifacts are the instruction mnemonics and their `#CHECK` encodings. Covered families include vector pack/popcount/replicate, subtract/shift/sum/select/string-range, load/store, unpack, zero, and vector floating-point convert/compare/arithmetic forms such as `wcdgb`, `wfadb`, `wfcdb`, `wfmadb`, `wfsqdb`, and `wftcidb`.

**Dependencies:** visible dependencies are LLVM’s MC test conventions and FileCheck-style comments. The file depends on the SystemZ assembler accepting z13 vector syntax, operand aliases, optional operands, and canonical printed register names. Some `w*` checks deliberately show `%f` output while source lines use both `%v` and `%f`, testing alias normalization.

**Integration role:** this file is part of the `llvm/test/MC/SystemZ` suite and protects the SystemZ backend’s instruction definitions, parser aliases, operand classes, immediate constraints, and encoder bit placement. The repeated boundary cases exercise high vector-register extension bits, element-size selector fields, mask/immediate fields, and D(X,B)-style memory operands.

**Risks:** the chunk starts mid-file, so the `RUN:` lines, target feature flags, and full test scope are not visible. The expected byte arrays are brittle by design: small TableGen or printer changes can cause widespread diffs. Duplicate source/check pairs appear intentional for alias coverage, but they make accidental copy-paste errors harder to spot. Several lines vary whitespace and register aliases, so cleanup tools could accidentally reduce coverage.

**Study notes:** read each block as “one mnemonic family plus edge operands.” The suffixes generally encode element width or mode, for example `b/h/f/g/q` variants, while optional immediates often default to `0` in the checked output. Memory tests validate accepted shorthand forms like bare displacement, base-only, index/base, and vector-indexed forms where applicable.
