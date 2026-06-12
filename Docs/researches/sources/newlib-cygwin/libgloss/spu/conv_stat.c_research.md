# Research: sources/newlib-cygwin/libgloss/spu/conv_stat.c

## Purpose
Converts PPE/JSRE `struct jsre_stat` fields into the target newlib `struct stat` layout used by SPU code.

## Important APIs/Data Structures
- Functions: `__conv_stat`.

## Control Flow
The file is declarative; build or preprocessor consumers interpret its contents rather than executing runtime control flow.

## Dependencies
- Includes: `sys/stat.h`, `jsre.h`.
- Depends on SPU local-store pointer conventions and, for JSRE wrappers, the PPE assisted-call runtime behind `__send_to_ppe`.

## Integration Points
- Integrated as a libc syscall or runtime symbol in SPU `libgloss.a`; newlib calls this symbol when application code uses the corresponding POSIX API.

## Risks
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: `sources/newlib-cygwin/libgloss/spu/Makefile.in` compiles `.c`, `.s`, and `.S` files and archives wrapper objects into `libgloss.a`.
- Runtime signal: successful SPU execution depends on PPE assist handling of the JSRE or Linux stop codes and correct errno/result writeback.
