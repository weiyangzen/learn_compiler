# Research: sources/uclibc-ng/libc/misc/glob/glob64.c

## Purpose
`glob64.c` compiles the GNU-style glob implementation as the large-file `glob64` ABI by defining `COMPILE_GLOB64` and including `glob.c`.

## Important APIs/Data Structures
- Includes `_lfs_64.h`, `<dirent.h>`, `<glob.h>`, `and <sys/stat.h>`.
- Defines `COMPILE_GLOB64` before inclusion.
- `glob.c responds by mapping stat`, `dirent`, `glob_t`, `glob`, `and globfree` to 64-bit forms.
- Public symbols become `glob64` and `globfree64`.

## Control Flow
The wrapper has no independent algorithm. It activates the `COMPILE_GLOB64` path in `glob.c`, so that the same GNU-style parser, directory matching, prefixing, sorting, and cleanup code is compiled with large-file types and names.

## Dependencies
- The listed `glob.c` implementation.
- Large-file support from `_lfs_64.h` and 64-bit stat/dirent APIs.
- GNU glob configuration selected by `glob/Makefile.in`.

## Integration Points
- Provides `glob64`/`globfree64` when the GNU glob variant is selected.
- Keeps 32-bit and 64-bit glob semantics aligned by sharing one implementation body.
- Links through the same hidden-symbol pattern as `glob.c`.

## Risks
- Any missing macro mapping in `glob.c` can leak 32-bit stat or dirent use into the 64-bit ABI.
- Implementation changes in `glob.c` affect this wrapper immediately.
- The file must not be selected together with the SUSv3 wrapper for the same public ABI.

## Test/Build Signals
- GNU glob builds should compile `glob64.o` with `COMPILE_GLOB64` defined.
- Tests should verify `glob64_t` offsets, append behavior, sorting, and `globfree64` cleanup.
- Behavior should mirror `glob.c` for all flags while preserving large-file stat behavior.
