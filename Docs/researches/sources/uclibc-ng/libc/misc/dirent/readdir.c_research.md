# Research: sources/uclibc-ng/libc/misc/dirent/readdir.c

## Purpose

`readdir.c` implements buffered directory entry iteration for `readdir`, and can be included by `readdir64.c` with alternate macros.

## Important APIs/Data Structures

- Public API by default: `struct dirent *readdir(DIR *dir)`.
- Macro parameters: `__READDIR`, `__DIRENT_TYPE`, `and __GETDENTS`.
- Uses `dd_size`, `dd_nextloc`, `dd_nextoff`, `dd_buf`, `and dd_lock from struct __dirstream`.

## Control Flow

The function validates the stream, locks it, refills `dd_buf` with `__GETDENTS` when the buffer is exhausted, returns the entry at `dd_nextloc`, advances by `d_reclen`, records `d_off`, unlocks, and returns null on end or error.

## Dependencies

It depends on `<dirent.h>`, `<errno.h>`, `<stddef.h>`, `and dirstream.h`; the getdents function is selected by macros.

## Integration Points

It is the core iterator used by callers directly and by `scandir`. On 64-bit word-size builds it aliases `readdir` to `readdir64`.

## Risks

The implementation returns a pointer into the stream buffer, so the result is invalidated by subsequent reads or close. It does not distinguish end-of-directory from error except through errno state.

## Test/Build Signals

Tests should iterate directories with multiple entries, verify `telldir` offsets after reads, and cover null input. Build signal includes `libc_hidden_def(__READDIR)` and possible `readdir64` alias.
