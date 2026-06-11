# Research: sources/mold/third-party/blake3/c/blake3_sse41_x86-64_windows_gnu.S

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse41_x86-64_windows_gnu.S`
- Purpose: MinGW/GNU assembler variant of the SSE4.1 x86-64 backend for Windows.
- Important symbols: exports the same three entry points and underscore aliases as the Unix file. The body is largely the same algorithmically, but prolog/epilog and argument loads are adapted to Win64.
- Dependencies: uses Win64 calling convention, including saving nonvolatile GPRs and XMM6-XMM15 in `blake3_hash_many_sse41`; data constants live in `.rdata`.
- Integration role: selected when building amd64 assembly on Windows with GCC/Clang-family toolchains rather than MSVC.
- Risks: Win64 ABI preservation is the main difference from Unix and easy to get wrong. The manual moves from `rcx/rdx/r8/r9` plus stack arguments make this version particularly sensitive to prototype drift.
- Study notes: compare this file against the Unix version to separate algorithmic logic from ABI glue. The extra XMM save/restore is the clearest Windows-specific requirement.
