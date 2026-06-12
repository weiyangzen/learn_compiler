# Research: sources/newlib-cygwin/winsup/cygwin/scandir.cc

## Purpose
This file implements the POSIX directory scanning helpers `scandir`, `alphasort`, and `versionsort` for Cygwin. It wraps the platform directory stream API (`opendir`, `readdir`, `closedir`) and returns a heap-allocated, optionally filtered and sorted array of copied `struct dirent` records.

## Important APIs/Data Structures
- `alphasort(const struct dirent **, const struct dirent **)` compares `d_name` fields with `strcoll`.
- `versionsort(const struct dirent **, const struct dirent **)` compares `d_name` fields with `strverscmp`.
- `scandir(const char *dir, struct dirent ***namelist, int (*select)(...), int (*compar)(...))` allocates a growing `struct dirent **` list and copies each accepted `dirent`.
- Uses `set_errno` from `cygerrno.h` to preserve the allocation failure reason after cleanup.

## Control Flow
`scandir` opens the directory, defaults the comparator to `alphasort`, then loops over `readdir`. For every entry that passes the optional selector it grows the pointer array by doubling, allocates a copy of the current `struct dirent`, stores it, and increments the count. On allocation failure it closes the directory, frees all copied entries and the list, sets `ENOMEM`, and returns `-1`. On success it closes the directory, sorts the array with `qsort`, writes `*namelist`, and returns the entry count.

## Dependencies
The implementation depends on Cygwin's `winsup.h`, POSIX `<dirent.h>`, `<stdlib.h>`, string collation/version comparison functions, and Cygwin errno plumbing. It assumes `struct dirent` can be copied by value and that the `readdir` result remains valid only until the next call, hence the explicit copy.

## Integration Points
The exported `extern "C"` functions are libc-facing APIs. Callers own both the returned pointer array and each `struct dirent *` element. The comparator cast passed to `qsort` matches the historical POSIX ABI shape but relies on compatible pointer layouts.

## Risks
The code copies `sizeof *ent`, so it depends on Cygwin's `struct dirent` containing a fixed-size name buffer rather than a flexible record length. `closedir` errors are intentionally ignored on the allocation-failure path. If `qsort` is called with `count == 0`, `nl` may be `NULL`, which is acceptable for standard `qsort` implementations but still worth preserving in tests.

## Test/Build Signals
Build coverage comes from libc/Cygwin export compilation. Runtime signals should include scanning empty directories, filtering all entries, default sorting, version sorting, and injected allocation failure cleanup. ABI tests should confirm callers can free all returned entries independently.
