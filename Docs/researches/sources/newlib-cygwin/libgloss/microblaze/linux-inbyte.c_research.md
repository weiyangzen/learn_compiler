# Research: sources/newlib-cygwin/libgloss/microblaze/linux-inbyte.c

## Purpose
Provides byte input helper for MicroBlaze Linux support.

## Important APIs/Data Structures
Defines `inbyte` style helper and calls `read(int, char *, int)`.

## Control Flow
Reads one byte from file descriptor 0 and returns it.

## Dependencies
Depends on Linux `read` wrapper.

## Integration Points
Supplies a familiar libgloss byte I/O primitive for code shared with bare-metal BSPs.

## Risks
EOF/error handling is compressed into a byte-returning interface.

## Test/Build Signals
Reading stdin under MicroBlaze Linux should return individual input bytes.
