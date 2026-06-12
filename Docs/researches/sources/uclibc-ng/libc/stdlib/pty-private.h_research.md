# Research: sources/uclibc-ng/libc/stdlib/pty-private.h

## Purpose

`sources/uclibc-ng/libc/stdlib/pty-private.h` provides private constants shared by PTY helper implementations.

## Important APIs and Data Structures

Important data definitions are `TTY_GROUP`, `PTY_FILENO`, `and _PATH_PT_CHOWN`, `protected by _PTY_PRIVATE_H`.

## Control Flow

There is no runtime control flow; the header supplies compile-time constants for PTY permission and helper paths.

## Dependencies

It has no direct include dependencies in this file.

## Integration Points

It integrates with PTY management sources such as grant/unlock/name helpers that need consistent group and helper path definitions.

## Risks

Risks include distro-specific group or helper path mismatches and stale assumptions about privileged PTY setup.

## Test and Build Signals

Signals are PTY helper builds and runtime PTY permission tests.
