# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-att.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-att.s`
- Purpose: 64-bit AT&T-syntax copy/move encoding checks for `vmovd` and `vmovw`.
- Important configuration: `-triple x86_64 --show-encoding`; uses high XMM/GPR registers plus RIP-relative addressing.
- Important symbols: memory load/store forms for `vmovd` and `vmovw`; `vmovd` is EVEX-encoded here because high registers require extended encoding.
- Coverage pattern: high-register memory ops, RIP-relative addressing, scaled-index-only forms, and signed displacement boundaries.
- Dependencies/integration role: ensures 64-bit address encoding and register-extension bits are correct for scalar move-style instructions, not just arithmetic/vector ops.
- Risks/study notes: this is again positive-only and mostly memory-focused. It is useful for comparing how the same mnemonic family encodes differently between 32-bit and 64-bit mode when high registers appear.
