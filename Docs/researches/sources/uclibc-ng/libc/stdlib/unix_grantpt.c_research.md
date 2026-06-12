# Research: sources/uclibc-ng/libc/stdlib/unix_grantpt.c

## Purpose

`sources/uclibc-ng/libc/stdlib/unix_grantpt.c` implements `grantpt` for Unix-style pseudo-terminals.

## Important APIs and Data Structures

Important APIs are `grantpt`, `helper pts_name`, `stat`, ownership/group lookups, resource-limit handling, and PTY path buffers.

## Control Flow

The code derives the slave PTY name, validates it, and adjusts ownership and permissions as required for the slave side.

## Dependencies

Direct dependencies: `<assert.h>`, `<errno.h>`, `<grp.h>`, `<limits.h>`, `<stdlib.h>`, `<string.h>`, `<sys/resource.h>`, `<sys/stat.h>`

## Integration Points

It integrates with `ptsname` and `unlockpt` in the PTY lifecycle after opening a master device.

## Risks

Risks include permission failures, path-buffer limits, group lookup differences, and security-sensitive ownership changes.

## Test and Build Signals

Signals are PTY creation tests under normal and unprivileged users, plus build checks for `PATH_MAX` configurations.
