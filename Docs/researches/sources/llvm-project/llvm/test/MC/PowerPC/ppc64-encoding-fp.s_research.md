# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-fp.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-fp.s`
- Purpose: exhaustive MC encoding regression for PPC64 floating-point instructions, checked for both big-endian and little-endian output via `llvm-mc --show-encoding`.
- Important symbols/config: `CHECK-BE`/`CHECK-LE` prefixes, `powerpc64-unknown-unknown` vs `powerpc64le-unknown-unknown`, and heavy use of dotted forms (`fmr.`/`fadd.`/etc.) to verify Rc-bit variants.
- Coverage spans load/store, moves, arithmetic, fused multiply-add families, conversion/rounding, compare/select, and FPSCR access (`mffs`, `mtfsf`, `mcrfs`, etc.), including newer forms like `mffsce`, `mffscdrn`, `fcpsgn`, `ftdiv`, `ftsqrt`.
- Dependencies/integration: this is a pure assembler-front-end test; it depends on PowerPC MC opcode tables, register parsing, endian byte emission, and alias printing staying stable.
- Risks: coverage is broad but still incomplete; explicit `FIXME` lines document missing support/tests for `fcmpo`, `mtfsb0.`, and `mtfsb1.`. Because the file is hand-enumerated, opcode-byte drift or mnemonic alias changes can be noisy to maintain.
- Study notes: repeated BE/LE byte reversal makes endian behavior easy to inspect; dotted/non-dotted pairs usually differ only in the low bit of the final opcode byte, and single- vs double-precision forms often differ by the primary opcode nibble (`0xfc` vs `0xec`).
