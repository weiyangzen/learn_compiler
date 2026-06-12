# Research: sources/newlib-cygwin/libgloss/spu/mremap_eaddr.c

## Purpose
Implements the SPU external-address `mremap_eaddr` wrapper by marshalling 64-bit effective-address arguments and forwarding the request through JSRE.

## Important APIs/Data Structures
- Functions: `mremap_eaddr`.
- JSRE opcode: `JSRE_MREMAP` (12) with signal code `JSRE_POSIX1_SIGNALCODE`.

## Control Flow
The public wrapper fills a small syscall request object or scalar argument, stores pointers/lengths as 32-bit local-store addresses where needed, calls `__send_to_ppe(JSRE_POSIX1_SIGNALCODE, JSRE_MREMAP, &request)`, then returns the result slot or a converted 64-bit value. Error propagation is centralized in `__send_to_ppe`, which reads errno from request slot 3.

## Dependencies
- Includes: `sys/mman.h`, `jsre.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.

## Integration Points
- Integrated as a libc syscall or runtime symbol in SPU `libgloss.a`; newlib calls this symbol when application code uses the corresponding POSIX API.

## Risks
- The request layout must match the PPE JSRE ABI exactly, including padding and 32-bit local-store addresses; mismatches corrupt arguments or errno/result slots.
- 64-bit effective-address return values are reconstructed from the request buffer, so alignment and endian assumptions are part of the ABI.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
