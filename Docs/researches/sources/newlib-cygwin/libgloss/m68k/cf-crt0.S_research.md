# Research: sources/newlib-cygwin/libgloss/m68k/cf-crt0.S

## Purpose

Provides the tiny ColdFire reset/start assembly stub that initializes stack state and transfers to the C startup routine.

## Important APIs and Data Structures

Exports weak `__reset` and global `__start`. Uses linker symbols `__stack`, weak `__heap_end`, and external `__start1`. In hosted builds it issues the semihosting `INIT_SIM` request sequence.

## Control Flow

`__reset` halts under hosted mode or falls into `__start`. `__start` loads `sp`, clears `fp`, loads heap limit into `d1`, optionally lets the debugger/simulator adjust stack and heap through semihosting, pushes heap limit and a dummy return address, then jumps to `__start1`.

## Dependencies

Depends on `asm.h`, ColdFire `halt`, the m68k semihosting sentinel sequence, and linker-provided memory symbols.

## Integration Points

Built as `cf-hosted-crt0.o` or `cf-unhosted-crt0.o` by `Makefile.in`. It hands off to `cf-crt1.c` for memory init and `main`.

## Risks

Hosted and unhosted behavior diverge at preprocessor time; a wrong `HOSTED` setting changes reset behavior. If semihosting does not adjust PC past the sentinel, execution reaches an invalid instruction.

## Test and Build Signals

Signals include correct crt object variants, valid stack at `__start1`, and simulator initialization only in hosted builds.
