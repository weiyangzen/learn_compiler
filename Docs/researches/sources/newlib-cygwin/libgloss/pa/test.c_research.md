# Research: sources/newlib-cygwin/libgloss/pa/test.c

## Purpose
PA board smoke test that exercises console output, LED/numeric output, integer arithmetic, and floating-point formatted printing.

## Important APIs/Data Structures
Uses external board helpers `led_putnum`, `putDebugChar`, `print`, and `putnum`, plus libc `printf`/`iprintf`. Local scalar variables drive simple integer and float formatting checks.

## Control Flow
`main` emits marker bytes/strings, performs small arithmetic, prints integer and floating-point values with multiple format specifiers, and ends with a completion message.

## Dependencies
Depends on the PA board support library, generic libgloss I/O shims, and libc formatted I/O.

## Integration Points
The PA makefile links this file into OP50N/W89K test executables and optionally converts them to S-records/disassemblies.

## Risks
Old-style C declarations and implicit int assumptions can warn or fail under stricter compiler modes. Floating-point output pulls in larger libc support and can mask board-I/O failures if only link success is checked.

## Test/Build Signals
Successful `test.o`, `op50n-test.x`, or `w89k-test.x` links plus recognizable console/LED output are the expected signals.
