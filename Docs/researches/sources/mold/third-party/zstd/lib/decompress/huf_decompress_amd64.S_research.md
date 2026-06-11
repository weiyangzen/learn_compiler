# Research: sources/mold/third-party/zstd/lib/decompress/huf_decompress_amd64.S

Source group: `group-007439-167c862589a1`
Grouped report: `Docs/researches/groups/group-007439-167c862589a1_research.md`

## `sources/mold/third-party/zstd/lib/decompress/huf_decompress_amd64.S`
Provides x86-64 BMI2 assembly implementations of the fast 4-stream Huffman decode loops used by `huf_decompress.c` for X1 and X2 tables. The file is compiled only when `ZSTD_ENABLE_ASM_X86_64_BMI2` is enabled.

Important symbols/configuration:
- Exported entry points:
  - `HUF_decompress4X1_usingDTable_internal_fast_asm_loop`
  - `HUF_decompress4X2_usingDTable_internal_fast_asm_loop`
  - underscore-prefixed aliases for Mach-O symbol naming.
- Uses `ZSTD_HIDE_ASM_FUNCTION` and `ZSTD_CET_ENDBRANCH` from `portability_macros.h`.
- ELF notes mark stack and, on aarch64, BTI/PAC properties even though the actual decode bodies are x86-64-only.

Dependencies:
- Consumes the `HUF_DecompressFastArgs` layout defined in C by fixed offsets:
  - `ip[4]`, `op[4]`, `bits[4]`, `dt`, `ilowest`, `oend`.
- Assumes BMI2 instructions such as `shrxq`/`shlxq`.

Integration role:
- Replaces the C fast loops for 4X1 and 4X2 decode when enabled and not disabled by runtime flags.
- Returns updated `ip/op/bits` state back into the shared args struct for C-side tail completion.

Risks:
- Very layout-sensitive: any C-side change to `HUF_DecompressFastArgs` would silently break these fixed offsets.
- Saves/restores all registers for simplicity, so correctness is easier than performance tuning, but calling convention handling must remain exact across Windows vs non-Windows.
- The loops rely on prevalidated bounds and recompute `olimit`; bugs here become memory safety issues, not just decode failures.

Study notes:
- Read alongside `HUF_DecompressFastArgs` and the C fast-loop equivalents in `huf_decompress.c`.
- The macros `GET_NEXT_DELT` / `DECODE_FROM_DELT` / `RELOAD_BITS` mirror the C logic closely enough to compare path-by-path.
