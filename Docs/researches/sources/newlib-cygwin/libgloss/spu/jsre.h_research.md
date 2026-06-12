# Research: sources/newlib-cygwin/libgloss/spu/jsre.h

## Purpose
Defines the JSRE assisted-call ABI used by SPU syscall wrappers, including the common signal code, opcode numbers, the PPE-side stat layout, and the `__conv_stat` declaration.

## Important APIs/Data Structures
- Macros/constants include `__JSRE_H`, `JSRE_POSIX1_SIGNALCODE`, `JSRE_CLOSE`, `JSRE_FSTAT`, `JSRE_GETPAGESIZE`, `JSRE_GETTIMEOFDAY`, `JSRE_LSEEK`, `JSRE_LSTAT`, `JSRE_MMAP`, `JSRE_MREMAP`, `JSRE_MSYNC`, `JSRE_MUNMAP`, `JSRE_OPEN`, `JSRE_READ`, `JSRE_SHM_OPEN`, `JSRE_SHM_UNLINK`, `JSRE_STAT`, `JSRE_UNLINK`, `JSRE_WRITE`, `JSRE_FTRUNCATE`, plus 39 more.
- Local/declared structs include `jsre_stat`.
- ABI constants: `JSRE_POSIX1_SIGNALCODE` is `0x2101`; operation macros range across file, metadata, directory, memory-map, sleep, and vectored I/O requests.

## Control Flow
The file is declarative; build or preprocessor consumers interpret its contents rather than executing runtime control flow.

## Dependencies
- Includes: `sys/stat.h`, `sys/syscall.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.

## Integration Points
- Included by most SPU syscall wrappers to keep opcode numbers and stat conversion ABI consistent.

## Risks
- The request layout must match the PPE JSRE ABI exactly, including padding and 32-bit local-store addresses; mismatches corrupt arguments or errno/result slots.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
