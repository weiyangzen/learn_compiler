# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-traps.c

## Purpose

Implements typed inline-assembly wrappers for the GEMDOS trap #1 and XBIOS trap #14 calls used by Atari libgloss.

## Important APIs and Data Structures

Exports trap functions declared in `atari-traps.h`. Uses `TRAP_BEGIN`, `TRAP_FUNC`, and `CLOBBER_REG` macros; returns values through `d0` and pushes arguments onto the supervisor stack in Atari ABI order.

## Control Flow

Each wrapper saves `a7` in `a3`, pushes function arguments and the trap function number, executes `trap #1` or `trap #14`, restores `a7`, and returns the `d0` result. The wrappers cover drive/path/file/time/process/random/supervisor-callback operations.

## Dependencies

Depends on GCC m68k inline assembly syntax, Atari trap calling convention, and `a3` being preserved as documented by Atari trap calls.

## Integration Points

All trap-backed Atari syscall files route OS interaction through this file, centralizing stack restoration and clobber declarations.

## Risks

Wrong argument push order or size corrupts trap calls. Clobber lists must stay accurate for optimization safety. The implementation assumes trap handlers leave `a3` intact so the user stack can be restored.

## Test and Build Signals

Signals include correct GEMDOS file operations, date/time reads and writes, path queries, random seeding, and supervisor callback execution under Atari TOS or emulator environments.
