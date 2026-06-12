# Research: sources/uclibc-ng/libc/misc/ftw/ftw64.c

## Purpose
`ftw64.c` builds the large-file variants of the file-tree-walk APIs by macro-renaming types, callbacks, stat functions, and public symbols before including `ftw.c`.

## Important APIs/Data Structures
- Defines `FTW_NAME ftw64` and `NFTW_NAME nftw64`.
- Defines compatibility internal names `__old_nftw64` and `__new_nftw64`.
- Maps `INO_T` to `ino64_t` and `STAT` to `stat64`.
- Maps stat operations to `lstat64` and `stat64`.
- Maps callback typedefs to `__ftw64_func_t` and `__nftw64_func_t`.
- Includes `ftw.c` as the implementation body.

## Control Flow
Compilation enters this file, sets the LFS macro environment, and then compiles the entire `ftw.c` walker with 64-bit inode/stat types and `ftw64`/`nftw64` symbol names. There is no separate traversal control flow in this wrapper.

## Dependencies
- `_lfs_64.h` for large-file feature definitions.
- The listed `ftw.c` implementation.
- Large-file stat and dirent support in libc.
- FTW callback typedefs from `<ftw.h>`.

## Integration Points
- Provides the LFS ABI for programs using `ftw64` and `nftw64`.
- Must remain semantically aligned with `ftw.c` because all behavior is inherited through inclusion.
- Selected by the FTW make rules alongside `ftw.c`.

## Risks
- Any macro omission can compile a mixed 32/64-bit ABI with wrong structure sizes or callback signatures.
- Bug fixes in `ftw.c` affect `ftw64` automatically, but wrapper-specific type mismatches may only show up in LFS builds.
- The include-based pattern makes standalone analysis of this file incomplete without `ftw.c`.

## Test/Build Signals
- A successful FTW-enabled build should compile `ftw64.o`.
- ABI tests should confirm callbacks receive `struct stat64` data and large inode values are preserved.
- Traversal behavior should match `ftw.c` for flags and errors.
