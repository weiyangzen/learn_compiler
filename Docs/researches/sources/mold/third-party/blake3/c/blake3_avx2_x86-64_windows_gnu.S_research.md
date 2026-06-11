# Research: sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_gnu.S

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx2_x86-64_windows_gnu.S`
- Purpose and role: Windows GNU-toolchain variant of the handwritten x86_64 AVX2 `hash_many` assembly backend, adapted to Windows calling convention and nonvolatile register rules.
- Important symbols and dependencies: same exported symbol pair as the Unix file, but with Windows prologue/epilogue conventions, large stack frame, and explicit saves/restores for nonvolatile XMM registers (`xmm6`-`xmm15`); uses the same embedded constant tables and 8/4/2/1-input structure.
- Risks and study notes: this file is especially ABI-sensitive because it bridges AVX code with Windows x64 register preservation requirements; behavior should be studied alongside the Unix assembly and `blake3_avx2.c` to separate algorithmic logic from calling-convention scaffolding.
