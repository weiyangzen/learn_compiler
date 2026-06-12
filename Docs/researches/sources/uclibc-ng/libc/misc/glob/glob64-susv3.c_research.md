# Research: sources/uclibc-ng/libc/misc/glob/glob64-susv3.c

## Purpose
`glob64-susv3.c` compiles the SUSv3 glob implementation as the large-file `glob64` ABI by setting type and symbol macros before including `glob-susv3.c`.

## Important APIs/Data Structures
- Defines `glob_t` as `glob64_t`.
- Renames `glob` to `glob64` and `globfree` to `globfree64`.
- Defines `__GLOB64` to suppress duplicate helper definitions where appropriate.
- Includes `_lfs_64.h`, `<dirent.h>`, `<glob.h>`, `and <sys/stat.h>` before including the shared implementation.

## Control Flow
The wrapper establishes a 64-bit compilation environment, then includes `glob-susv3.c`. The control flow, matching, allocation, and cleanup behavior are inherited from that file; this file only controls ABI names and large-file types.

## Dependencies
- The listed `glob-susv3.c` implementation.
- Large-file headers and `glob64_t` definitions.
- 64-bit dirent/stat APIs selected inside the included source.

## Integration Points
- Provides `glob64` and `globfree64` for the SUSv3 glob configuration.
- Must stay paired with the same variant selected by `glob/Makefile.in`.
- Shares helper declarations from `glob-susv3.c` rather than duplicating algorithm code.

## Risks
- Macro drift can produce an ABI mismatch between `glob64_t`, stat types, and the public symbol names.
- All implementation risks from `glob-susv3.c` apply here, including match-node ownership in `globfree64`.
- Because this is include-based, changes in `glob-susv3.c` can affect 64-bit symbols without touching this file.

## Test/Build Signals
- SUSv3 non-GNU glob builds should compile `glob64-susv3.o`.
- ABI tests should exercise large-file paths and verify `globfree64` frees results correctly.
- Behavioral tests should match `glob-susv3.c` except for 64-bit structure types.
