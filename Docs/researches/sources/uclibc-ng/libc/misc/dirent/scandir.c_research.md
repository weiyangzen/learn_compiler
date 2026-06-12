# Research: sources/uclibc-ng/libc/misc/dirent/scandir.c

## Purpose

`scandir.c` implements `scandir`, collecting selected directory entries into an allocated array and optionally sorting them.

## Important APIs/Data Structures

- Public API by default: `int scandir(const char *dir, struct dirent ***namelist, selector, compar)`.
- Macro parameters: `__SCANDIR`, `__DIRENT_TYPE`, `and __READDIR` for 64-bit reuse.
- Uses `opendir`, `readdir`, `closedir`, `malloc`, `realloc`, `free`, `memcpy`, `and qsort`.

## Control Flow

It opens the directory, preserves errno, loops over entries, applies the optional selector, grows the pointer array, copies selected records, handles errno-bearing failures by freeing partial results, closes the stream, restores errno, sorts if a comparator is provided, and stores the final list in `*namelist`.

## Dependencies

It depends on `<dirent.h>`, `<string.h>`, `<stdlib.h>`, `<errno.h>`, `and dirstream.h`.

## Integration Points

It ties together the dirent stream APIs with sorting helpers such as `alphasort` and `versionsort`. `scandir64.c` reuses the body for large-file records.

## Risks

Allocation failure relies on errno state to trigger cleanup; selector functions can mutate errno, so the code resets errno after ignored selector/readdir outcomes. Callers own all returned allocations.

## Test/Build Signals

Tests should cover selector filtering, comparator sorting, empty directories, allocation failure if injectable, and errno restoration. Build signal is the 64-bit alias on `__WORDSIZE == 64`.
