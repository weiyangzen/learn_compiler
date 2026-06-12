# Research: sources/newlib-cygwin/libgloss/spu/dirfuncs.c

## Purpose
Implements SPU directory operations as JSRE calls while managing a small local `DIR` slot pool and embedded `struct dirent` storage.

## Important APIs/Data Structures
- Functions: `opendir`, `closedir`, `readdir`, `rewinddir`, `seekdir`, `telldir`.
- Macros/constants include `SPE_OPENDIR_MAX`.
- Local/declared structs include `dirent`.
- JSRE opcodes: directory calls use `JSRE_OPENDIR` (55), `JSRE_CLOSEDIR` (56), `JSRE_READDIR` (57), `JSRE_REWINDDIR` (58), `JSRE_SEEKDIR` (59), and `JSRE_TELLDIR` (60) with signal code `JSRE_POSIX1_SIGNALCODE`.

## Control Flow
Directory open scans the fixed `spe_dir` array for a free slot, asks the PPE to open the directory, stores the returned 64-bit PPE DIR handle, and later directory operations pass that handle back through JSRE. Close attempts to free the local slot even when the PPE close fails.

## Dependencies
- Includes: `stdint.h`, `unistd.h`, `dirent.h`, `errno.h`, `jsre.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.

## Integration Points
- Integrated as a libc syscall or runtime symbol in SPU `libgloss.a`; newlib calls this symbol when application code uses the corresponding POSIX API.

## Risks
- The request layout must match the PPE JSRE ABI exactly, including padding and 32-bit local-store addresses; mismatches corrupt arguments or errno/result slots.
- Only four directory streams are available, invalid non-NULL `DIR *` values are not fully validated, and operations assume a valid local slot.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
