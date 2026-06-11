# Research: sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s/chunk-6f9bd22d2acb-00001-of-00002_research.md` |
| 2 | 262144-385302 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s/chunk-6f9bd22d2acb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6f9bd22d2acb-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s`

**Purpose:** This is an LLVM MC regression test for ARM/Thumb NEON `vld*` and `vst*` alignment operands. It verifies both successful encodings and assembler diagnostics for invalid explicit alignments such as `[r4:16]`, `[r4:32]`, `[r4:128]`, or `[r4:256]` depending on instruction form.

**Test configuration:** The visible `RUN` lines invoke:

```sh
not llvm-mc -triple=thumbv7-apple-darwin -show-encoding < %s > %t 2> %t.err
FileCheck < %t %s
FileCheck --check-prefix=CHECK-ERRORS < %t.err %s
```

The `not` wrapper is intentional: the file contains invalid assembly cases, so `llvm-mc` is expected to fail while still emitting encodings for valid cases to stdout and diagnostics to stderr.

**Important symbols and patterns:** There are no functions or labels; the important “symbols” are test directives and instruction forms. The chunk covers many NEON load/store variants: `vld1`, `vld2`, `vld3`, `vld4`, and the beginning of `vst1`. It tests element widths `.8`, `.16`, `.32`, `.64`, register-list shapes like `{d0}`, `{d0, d1}`, `{d0, d1, d2}`, `{d0, d1, d2, d3}`, deinterleaved/even register lists like `{d0, d2}`, `{d0, d2, d4}`, `{d0, d2, d4, d6}`, lane forms like `{d0[2]}`, `{d0[1], d1[1]}`, and replicate forms like `{d0[]}`.

**Alignment behavior under test:** The file systematically checks that permitted alignments vary by instruction family, element width, and register grouping. Examples visible in the chunk include “alignment must be 64 or omitted”, “64, 128 or omitted”, “64, 128, 256 or omitted”, “16 or omitted”, “32 or omitted”, and “alignment must be omitted”. Valid encodings are checked with exact byte sequences, so the test covers both parser validation and binary encoding bits.

**Dependencies and integration role:** This test depends on LLVM’s lit test runner conventions, `llvm-mc`, and `FileCheck`. It belongs to the MC ARM test suite and protects the ARM assembler/parser plus encoder behavior for Thumbv7 NEON memory alignment syntax. The `CHECK-ERRORS` stream validates diagnostic text and caret positions, tying the test to user-facing error reporting as well as ABI/binary-tooling behavior.

**Risks:** The test is large and repetitive, so copy/paste drift is a real maintenance risk. Some visible `CHECK` lines intentionally or accidentally canonicalize register lists differently from input, such as checks for `{d0[2], d1[2]}` after input using `{d0[2], d2[2]}` in a writeback case, and similar `vld3`/`vld4` replicated-list checks. Those may reflect assembler canonicalization, but they are worth treating carefully when editing. Diagnostic wording and caret spacing are brittle: parser changes can fail the test even if semantic validation remains correct.

**Study notes:** Read this as a matrix test. The key dimensions are load/store count (`1`-`4`), element size, register list shape, addressing mode (`[r4]`, `[r4]!`, `[r4], r6`), and explicit alignment. Valid alignments are encoded in the third byte nibble patterns, while invalid alignments are expected to produce precise diagnostics. The provided chunk is partial and ends mid-`vst1.16` diagnostics, so no conclusions should be drawn about later store variants beyond the visible portion.

### Chunk 2: `chunk-6f9bd22d2acb-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/ARM/neon-vld-vst-align.s`

This chunk is a large LLVM MC assembler/disassembler regression test for ARM NEON store alignment syntax. It exercises `vst1`, `vst2`, `vst3`, and `vst4` forms with element widths `.8`, `.16`, `.32`, and `.64`, covering whole-register lists, multi-register structures, and lane-indexed forms such as `{d0[1]}` or `{d0[1], d2[1], d4[1]}`.

Important visible test machinery is LLVM `FileCheck`-style comments: `@ CHECK:` verifies accepted assembly and exact machine encodings, while `@ CHECK-ERRORS:` verifies assembler diagnostics for invalid alignment suffixes. The tested memory operands use `[r4]`, `[r4:<align>]`, `[r4]!`, and `[r4:<align>], r6`, so the chunk covers no writeback, immediate writeback, and register post-index forms. Encodings show alignment changing specific instruction bits, for example `:64`, `:128`, and `:256` producing different third-byte values.

The main configuration under test is the allowed alignment set per instruction shape. Examples visible here include single `vst1.32 {d0}` accepting omitted or `:64` only, two-register `vst1.32 {d0, d1}` accepting omitted/`:64`/`:128`, four-register `vst1.*` and many `vst2`/`vst4` full-register forms accepting omitted/`:64`/`:128`/`:256`, and some lane forms accepting narrower sets such as `:16`, `:32`, `:64`, or no explicit alignment at all. Invalid cases assert exact diagnostics like `alignment must be 64 or omitted` and caret locations under the memory alignment suffix.

Dependencies are the LLVM MC test runner, ARM target assembler/disassembler support, and FileCheck prefixes `CHECK` and `CHECK-ERRORS` defined outside this chunk. The file’s integration role is to pin ARM NEON alignment parsing, diagnostic wording, and binary encoding behavior. It is especially ABI/binary-tooling relevant because these encodings affect generated object bytes and disassembly round-trips.

Risks in this test are mostly maintenance risks: it is highly repetitive, so copy/paste drift is easy. A few visible `CHECK` lines for spaced lane-register forms appear to canonicalize or differ from the source register list, such as source `{d0[1], d2[1], d4[1]}` paired with a check spelling `{d0[1], d1[1], d2[1]}` for a writeback case. That may be intentional disassembler canonicalization, but it is a place to study carefully before editing.

Study notes: read each block as a matrix of instruction kind, element width, register-list shape, addressing mode, and alignment suffix. The negative checks are as important as the positive encodings because this file validates user-facing assembler errors, not just accepted opcodes. The chunk begins mid-file, so earlier run lines, target triples, and initial `CHECK` prefix setup are not visible here.
