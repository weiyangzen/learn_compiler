# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-att.s

Source group: `group-006970-7de8ac5405e5`
Grouped report: `Docs/researches/groups/group-006970-7de8ac5405e5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-att.s`
- Purpose: 64-bit AT&T-syntax encoding test for the same AVX10.2 conversion family, validating parser, printer, and encoder behavior under `x86_64`.
- Configuration: `llvm-mc -triple x86_64 --show-encoding %s | FileCheck %s`. Operand order is AT&T-style, so this complements the Intel-syntax coverage instead of duplicating it.
- Important symbols: the same convert mnemonics as the 32-bit file, plus visible alias/specialized spellings in some memory forms such as `vcvtph2bf8x`/`y`, `vcvtph2bf8sx`/`sy`, `vcvtph2hf8x`/`y`, `vcvtph2hf8sx`/`sy`.
- Coverage focus: high-numbered vector registers (`%xmm22`..`%zmm24`), mask register `%k7`, RIP-relative addressing, extended GPRs (`%r8`, `%r14`), broadcasts, SAE controls, and large signed displacements in 64-bit addressing modes.
- Dependencies and integration role: exercises the 64-bit X86 MC assembler path, especially EVEX register encoding with extended register numbers and RIP-relative memory printing.
- Risks: still positive-only and byte-fragile; alias-heavy cases add maintenance risk because spelling and canonicalization changes can break many checks at once.
- Study notes: useful for comparing how the same opcode family looks in AT&T operand order and how EVEX register-extension bits show up once registers move beyond the legacy `%xmm0-%xmm15` range.
