# Research: sources/uclibc-ng/libc/misc/ftw/ftw.c

## Purpose
`ftw.c` implements `ftw` and `nftw` using a descriptor-limited recursive directory walker adapted for uClibc.

## Important APIs/Data Structures
- Public entry points are `FTW_NAME` and `NFTW_NAME`, macro-renamed to `ftw`/`nftw` or reused by `ftw64.c`.
- `struct ftw_data holds open-directory slots`, `the mutable path buffer`, `struct FTW` callback metadata, traversal flags, callback pointer, start device, and known-object tree.
- `struct dir_data` stores either an open `DIR *` or buffered directory entry names when descriptor pressure forces a stream close.
- `struct known_object` records `(dev, ino)` pairs for cycle detection in logical walks.
- Helpers include `open_dir_stream`, `process_entry`, `ftw_dir`, `ftw_startup`, `add_object`, `find_object`, `and object_compare`.

## Control Flow
`ftw_startup` validates the root, initializes buffers and descriptor slots, optionally changes into the root parent for `FTW_CHDIR`, stats the starting object, records the mount device, and dispatches to `ftw_dir` or the callback. `ftw_dir` opens a directory, reports it before or after children depending on `FTW_DEPTH`, changes directory if requested, iterates entries through `process_entry`, restores path/level/base state, and returns to the parent directory. `process_entry` appends an entry name to the path buffer, chooses stat or lstat based on `FTW_PHYS`, maps failures to `FTW_NS`/`FTW_SLN`, enforces `FTW_MOUNT`, checks logical cycles, and calls either `ftw_dir` or the user callback.

## Dependencies
- Directory and file APIs: `opendir`, `readdir64`, `closedir`, `dirfd`, `stat`, `lstat`, `fchdir`, `chdir`, `and getcwd`.
- Search tree APIs `tsearch`, `tfind`, `and tdestroy` for cycle tracking.
- Feature macros `__UCLIBC_HAS_FTW__`, `__UCLIBC_HAS_NFTW__`, `_LIBC`, and large-file macro substitutions.
- Callback typedefs from `<ftw.h>`.

## Integration Points
- Exports POSIX `ftw` and `nftw` traversal services to libc users.
- The same body is reused by `ftw64.c` to provide LFS versions.
- Maps internal nftw-style flags back to the smaller `ftw` callback flag set through `cvt_arr`.

## Risks
- Changing directories during traversal can leak cwd state if error paths skip restoration.
- Descriptor limiting buffers remaining entries into heap memory; allocation failures during this fallback must preserve errno and close streams correctly.
- Logical traversal depends on complete `(dev, ino)` tracking to avoid cycles.
- `FTW_ACTIONRETVAL` handling must normalize skip/stop codes exactly or callbacks observe wrong control behavior.
- The file relies on macro renaming for 64-bit builds, so type/function substitutions must remain consistent.

## Test/Build Signals
- Builds when either `UCLIBC_HAS_FTW` or `UCLIBC_HAS_NFTW` selects the FTW objects.
- Tests should cover `ftw`, `nftw`, `FTW_PHYS`, `FTW_MOUNT`, `FTW_CHDIR`, `FTW_DEPTH`, `FTW_ACTIONRETVAL`, unreadable directories, broken symlinks, descriptor limits, and cycles.
- LFS tests should verify the same traversal through the `ftw64.c` wrapper.
