# Research: sources/newlib-cygwin/libgloss/spu/syscalls.c

## Purpose
Implements `__send_to_ppe`, the core JSRE bridge that synthesizes a small SPU stop-function vector, executes `stop` through a function pointer, updates `errno`, and returns the PPE result slot.

## Important APIs/Data Structures
- Functions: `__send_to_ppe`.

## Control Flow
The bridge packs the opcode and low 24 bits of the request pointer into a stop-function vector, executes it after `sync`, copies PPE errno into newlib `errno` when nonzero, and returns word zero of the request block.

## Dependencies
- Includes: `spu_intrinsics.h`, `errno.h`, `jsre.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.

## Integration Points
- Integrated as a libc syscall or runtime symbol in SPU `libgloss.a`; newlib calls this symbol when application code uses the corresponding POSIX API.

## Risks
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
