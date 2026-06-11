# Research: sources/mold/third-party/zlib/adler32.c

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/adler32.c`
- Implements Adler-32 checksum calculation and checksum combination helpers. It is part of zlib’s public checksum API and handles both incremental updates and combination of chunk checksums.
- Important symbols/config: `BASE 65521`, `NMAX 5552`, loop-unroll macros `DO1/DO2/DO4/DO8/DO16`, public APIs `adler32_z`, `adler32`, `adler32_combine`, `adler32_combine64`, and internal `adler32_combine_`.
- Dependencies/integration: includes `zutil.h` for zlib types/macros; `adler32_z` is the size-aware core, while `adler32` is a `uInt` wrapper for ABI compatibility.
- Risks/study notes: `NO_DIVIDE` changes the reduction algorithm and assumes `BASE == 65521`; combination logic returns `0xffffffffUL` on negative length as a debugging clue, which is intentionally invalid rather than a rich error channel.
