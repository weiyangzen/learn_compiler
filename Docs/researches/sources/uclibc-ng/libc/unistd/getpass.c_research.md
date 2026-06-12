# Research: sources/uclibc-ng/libc/unistd/getpass.c

## Purpose

Implements legacy `getpass`, reading a password with terminal echo disabled.

## Important APIs/Data Structures

Uses `/dev/tty`, `FILE *` streams, `struct termios`, `tcgetattr`, `tcsetattr`, static malloc-backed buffer, and `TCSASOFT` fallback.

## Control Flow

The function opens `/dev/tty` or falls back to stdin/stderr, disables `ECHO`, writes the prompt, reads one line into a fixed buffer, restores terminal settings, closes tty if opened, strips newline, and returns the static buffer.

## Dependencies

Depends on `<stdio.h>`, `<string.h>`, `<termios.h>`, `<unistd.h>`, and `<malloc.h>` under legacy feature macros.

## Integration Points

Integrated with old BSD/XOpen applications requesting passwords; modern code usually uses safer alternatives.

## Risks

Static storage, fixed buffer size, and terminal restoration on interrupted paths are the main risks.

## Test/Build Signals

Signals are interactive/pty tests verifying echo restoration, newline stripping, fallback behavior, and repeated calls.
