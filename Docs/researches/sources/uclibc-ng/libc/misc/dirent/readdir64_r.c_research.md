# Research: sources/uclibc-ng/libc/misc/dirent/readdir64_r.c

## Purpose

`readdir64_r.c` emits the large-file `readdir64_r` implementation on non-64-bit word-size builds by including `readdir_r.c` with 64-bit macros.

## Important APIs/Data Structures

- Selector macros: `__READDIR_R readdir64_r`, `__DIRENT_TYPE struct dirent64`, `and __GETDENTS __getdents64`.
- Gated by `<_lfs_64.h>` and `__WORDSIZE != 64`.

## Control Flow

For non-64-bit builds the preprocessor selects the 64-bit variant of the shared `readdir_r.c` algorithm. For 64-bit builds the base file's alias provides `readdir64_r`.

## Dependencies

It depends on LFS headers and the shared readdir_r implementation.

## Integration Points

It integrates large-file directory records with the legacy reentrant API.

## Risks

The same caller-buffer-size risk as `readdir_r` applies. The word-size gate must stay synchronized with aliases in `readdir_r.c`.

## Test/Build Signals

Build validation should check symbol presence on 32-bit and absence of duplicates on 64-bit. Runtime tests mirror `readdir_r` with `struct dirent64`.
