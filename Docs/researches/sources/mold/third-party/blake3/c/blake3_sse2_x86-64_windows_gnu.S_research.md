# Research: sources/mold/third-party/blake3/c/blake3_sse2_x86-64_windows_gnu.S

Source group: `group-007387-eabb14a7048d`
Grouped report: `Docs/researches/groups/group-007387-eabb14a7048d_research.md`

## `sources/mold/third-party/blake3/c/blake3_sse2_x86-64_windows_gnu.S`
- Purpose: MinGW/GNU-assembler Windows x64 variant of the same SSE2 BLAKE3 backend, exporting the same three public entry points and underscore aliases.
- ABI/configuration: adapts to Windows x64 calling convention by remapping `rcx/rdx/r8/r9` into the internal register layout and saving/restoring nonvolatile SIMD state (`xmm6`-`xmm15`) in `blake3_hash_many_sse2`; the shorter entry points save the subset they clobber.
- Important symbols: function bodies closely mirror the Unix file: 4-way `hash_many`, 2-way and 1-way tails, plus single-block `compress_in_place` and `compress_xof`. Read-only constants live in `.rdata`.
- Dependencies/integration role: same algorithmic contract as the Unix file, but packaged for the GNU-on-Windows toolchain. The dual symbol names cover differing linker naming expectations.
- Risks/study notes: this is effectively a second hand-maintained copy of the same algorithm with ABI glue changes. The main review points are Windows register preservation, stack layout offsets for extra parameters, and keeping the tail paths identical to the Unix/MSVC variants.
