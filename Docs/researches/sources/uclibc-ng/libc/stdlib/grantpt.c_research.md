# Research: sources/uclibc-ng/libc/stdlib/grantpt.c

## Purpose

`sources/uclibc-ng/libc/stdlib/grantpt.c` implements pseudo-terminal allocation or permission setup support.

## Important APIs/Data Structures

Visible functions are `grantpt; compile-time selectors are DEVPTS_SUPER_MAGIC`, `DEVFS_SUPER_MAGIC`, `grantpt; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data includes /dev/ptmx` and BSD pty path templates, PTY name buffers, filesystem magic checks, file descriptors, and permission/group handling delegated to included helpers.

## Control Flow

The code tries the configured Unix98/devpts path where available, falls back to BSD pty name scanning when needed, opens the master side, and for grant operations validates the device filesystem before applying ownership/permission changes through helper code.

## Dependencies

Depends on errno, fcntl/open, unistd, paths, statfs, PTY internals included from local helper files, and uClibc PTY feature configuration.

## Integration Points

Integrates with `posix_openpt`, `getpt`, `grantpt`, `and downstream terminal setup routines such as unlockpt and ptsname` selected elsewhere.

## Risks

Risks include filesystem detection, fallback path races, descriptor flags, permissions, and behavior differences between devpts, devfs, and BSD pty layouts.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
