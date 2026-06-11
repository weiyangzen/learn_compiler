# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s/chunk-d7a7f8879c77-00001-of-00002_research.md` |
| 2 | 262144-297678 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s/chunk-d7a7f8879c77-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d7a7f8879c77-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s`

Partial view of a large LLVM MC negative test for AArch64 NEON/SIMD diagnostics. The file feeds deliberately invalid assembly to `llvm-mc` and checks stderr with `FileCheck`:

```
// RUN: not llvm-mc -triple aarch64-none-linux-gnu -mattr=+neon,+fprcvt < %s 2> %t
// RUN: FileCheck --check-prefix=CHECK-ERROR < %t %s
```

Purpose: validate that the AArch64 assembler rejects bad NEON/vector/scalar forms with expected diagnostics and caret locations. The test covers many instruction families: vector integer/floating arithmetic, logical ops, immediates, compares, shifts, narrowing/widening, lane forms, loads/stores, scalar SIMD ops, conversions, AES forms, and feature-gated FP16 cases.

Important configuration and symbols:
- Target is `aarch64-none-linux-gnu`.
- Enabled attributes are `+neon,+fprcvt`.
- `fullfp16` is intentionally not enabled; many `.h` floating-point vector forms are expected to fail with `instruction requires: fullfp16`.
- `CHECK-ERROR` is the active FileCheck prefix.
- The “symbols” are assembly mnemonics and operands rather than code declarations: e.g. `add`, `fadd`, `movi`, `fmla`, `sshll`, `ld1`, `st4`, `ins`, `smov`, `fcvtzs`, `frintn`, `aese`.

Dependencies:
- LLVM lit-style test runner semantics for `RUN:` lines.
- `llvm-mc` AArch64 parser/diagnostic behavior.
- `FileCheck` matching, including regex alternations such as `{{expected|immediate must be an}}`.
- AArch64 register/vector syntax validation, lane bounds, immediate ranges, and feature predicates.

Integration role: this is a regression test for the MC assembler frontend, especially operand-class matching and diagnostic stability. It does not test generated encodings or runtime behavior; it verifies parse/validation failure paths and error text.

Risks and maintenance notes:
- The test is highly brittle to diagnostic wording, caret-column changes, and parser recovery order.
- Some visible directives use `CHECK:ERROR` or plain `CHECK:` even though only `CHECK-ERROR` is configured, so those lines are not checked by this RUN line as written.
- There is a visible uncommented caret marker in the `st1 ... #24` post-index block; as source text, that can become an extra assembler error rather than a FileCheck expectation.
- Several sections intentionally rely on missing `fullfp16`; enabling that feature in the RUN line would invalidate many expected errors.
- This chunk is only part 1 of 2, so later checks or trailing context are unavailable here.

Study notes: read this file as a catalog of invalid AArch64 NEON operand shapes. The recurring patterns are mismatched vector lane counts/types, unsupported element widths, invalid lane indexes, immediate bounds, malformed register lists, bad post-index amounts, and aliases with reversed operands. For assembler work, it is useful for understanding which diagnostics LLVM currently promises for invalid SIMD syntax.

### Chunk 2: `chunk-d7a7f8879c77-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-diagnostics.s`

Partial view of an LLVM MC AArch64 assembler diagnostic test. This chunk is negative-test assembly: it intentionally feeds invalid NEON/crypto/scalar SIMD operands to the AArch64 assembler and checks exact diagnostics with FileCheck-style comments.

Purpose:
- Verifies operand validation and diagnostic locations for AArch64 NEON, crypto, table lookup, permutation, scalar by-element multiply, scalar duplicate, floating-point conversion, and floating-point absolute difference instructions.
- Ensures errors distinguish cases such as `invalid operand for instruction`, `too few operands for instruction`, `invalid vector kind qualifier`, `invalid number of vectors`, and invalid vector lane ranges.

Important symbols/configuration:
- Test directives are comments using `// CHECK:` and `// CHECK-ERROR:` prefixes.
- Uses FileCheck location variables such as `[[ @LINE-1 ]]` to assert line/column diagnostic positions.
- Instruction families covered in this chunk include:
  - Crypto: `aesd`, `aesmc`, `aesimc`, `sha1h`, `sha1su1`, `sha256su0`, `sha1c`, `sha1p`, `sha1m`, `sha1su0`, `sha256h`, `sha256h2`, `sha256su1`
  - Extract/permutation: `ext`, `uzp1`, `uzp2`, `zip1`, `zip2`, `trn1`, `trn2`
  - Scalar by-element FP/integer multiply forms: `fmul`, `fmulx`, `fmla`, `fmls`, `sqdmlal`, `sqdmlsl`, `sqdmull`, `sqdmulh`, `sqrdmulh`
  - Scalar/vector element movement: `dup`
  - Table lookup: `tbl`, `tbx`
  - Scalar conversions: `fcvtxn`, `fcvtas`, `fcvtau`, `fcvtms`, `fcvtmu`, `fcvtns`, `fcvtnu`, `fcvtps`, `fcvtpu`, `fcvtzs`, `fcvtzu`
  - Scalar FP arithmetic: `fabd`

Dependencies:
- Depends on LLVM’s AArch64 MC assembler/parser behavior and FileCheck matching.
- The assembly syntax depends on AArch64 SIMD/vector register forms such as `v0.8b`, `v1.4s`, scalar registers `s0`, `d0`, `h0`, `b0`, and lane selectors like `v10.s[4]`.

Integration role:
- Part of the LLVM test suite for `llvm/test/MC/AArch64`.
- Acts as regression coverage for assembler diagnostics, especially precise caret placement and operand-class rejection.
- ABI/binary-tooling relevance comes from validating the assembler frontend before invalid instructions can reach encoding/object emission.

Risks:
- Diagnostic text or caret-column changes in the assembler will break this test even if semantic rejection remains correct.
- The chunk includes duplicated “Permutation with 3 vectors” blocks for `uzp/zip/trn`; duplication may be intentional coverage or historical redundancy, but it increases maintenance cost.
- Some checks use generic lane-range text while others expect exact ranges such as `[0, 1]`; parser diagnostic normalization could affect only part of the file.

Study notes:
- This is not executable algorithmic code; it is specification-by-test for invalid AArch64 assembly forms.
- The main behavior to understand is operand typing: vector arrangement consistency, legal scalar/vector register classes, table-list vector counts, and lane index bounds.
- When changing AArch64 operand parsing, this file is useful for confirming that failures are reported at the operand that users need to fix, not merely that assembly fails.
