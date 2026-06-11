# Research: sources/mold/third-party/blake3/c/blake3_avx512_x86-64_windows_gnu.S

Source group: `group-007385-55e3c6aa9014`
Grouped report: `Docs/researches/groups/group-007385-55e3c6aa9014_research.md`

## `sources/mold/third-party/blake3/c/blake3_avx512_x86-64_windows_gnu.S`
- Purpose: GNU-style Windows x86-64 assembly backend for the same AVX-512 BLAKE3 routines. It exports `blake3_hash_many_avx512`, `blake3_compress_in_place_avx512`, and `blake3_compress_xof_avx512`; unlike the Unix file shown here, there is no visible `blake3_xof_many_avx512`.
- Configuration and ABI handling: this file is primarily about Win64 calling convention adaptation. It remaps arguments from `rcx/rdx/r8/r9` plus stack slots, saves/restores nonvolatile GPRs and XMM registers (`xmm6`-`xmm15` in `hash_many`, smaller save set in the single-block routines), and stores constants in `.rdata`.
- Important symbols: the same permutation and constant tables appear here: `INDEX0`, `INDEX1`, `ADD0`, `ADD1`, `ADD16`, `BLAKE3_BLOCK_LEN`, and `BLAKE3_IV*`. Stack offsets differ from the Unix file because of Win64 home space and callee-saved register rules.
- Core implementation shape: `blake3_hash_many_avx512` is structurally the same 16-lane ZMM kernel plus 8/4/2/1 tails, with counter initialization via `ADD0/ADD1`, per-block flag handling from stack-passed bytes, and output transposition before store. `blake3_compress_in_place_avx512` and `blake3_compress_xof_avx512` are compact single-block compressors that implement the same 7-round BLAKE3 mixing sequence using XMM registers.
- Dependencies and integration role: this is the Windows GNU ABI companion to the Unix assembly, intended to be selected by build/target logic in the third-party BLAKE3 subtree. It relies on the same external semantic contract as the Unix version, but with different register/stack argument locations.
- Risks: the Windows file adds another layer of fragility through ABI preservation requirements; missing a nonvolatile XMM restore would corrupt callers. The code is nearly line-for-line duplicated from the Unix kernel, so platform fixes can drift. Because `xof_many` is absent here, higher-level dispatch must avoid assuming feature parity across these two source files.
- Study notes: compare this file against the Unix variant to separate algorithm logic from ABI scaffolding. The meaningful differences are mostly prologue/epilogue, saved registers, stack offsets, and section names; the round function and transpose strategy are otherwise the same.
