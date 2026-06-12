# Research: sources/make/src/vmsfunctions.c

## Purpose

`vmsfunctions.c` provides OpenVMS compatibility helpers: a dirent-style RMS directory implementation for older systems and utilities to derive VMS command/progname strings from `argv[0]`.

## Important APIs and Data Structures

- Under `HAVE_VMSDIR_H`, `opendir()`, `readdir()`, and `closedir()` implement directory enumeration with RMS FAB/NAM structures.
- `uppercasify()` optionally normalizes filenames on case-insensitive filesystems.
- `vms_command(argv0)` returns an allocated `"mcr <argv0>"` command string.
- `vms_progname(argv0)` extracts the executable name from a VMS file specification using NAM or NAML parsing.

## Control Flow

`opendir()` builds a `*.*;` search spec, initializes RMS structures, and calls `sys$parse()`. `readdir()` calls `sys$search()`, fills a single reusable `struct direct`, derives a file id from `nam$w_fid`, copies the name/type portion, and optionally uppercases it. `closedir()` frees RMS parse buffers and the `DIR`.

`vms_progname()` initializes FAB plus either NAML or NAM output buffers, requests syntax-only parsing, and returns a heap copy of the parsed name; on parse failure or empty name it returns `"make"`.

## Dependencies

The file depends on `makeint.h`, `debug.h`, `job.h`, `<rms.h>`, optional `<starlet.h>`, and `vmsdir.h`. It uses RMS globals such as `cc$rms_fab`, `cc$rms_nam`, `cc$rms_naml`, and system services `sys$parse()` / `sys$search()`.

## Integration Points

The directory functions connect VMS RMS filesystem scanning to make's directory cache. `vms_command()` and `vms_progname()` support VMS command invocation and recursive make setup when CRTL-provided `argv[0]` is a full VMS file specification.

## Risks

RMS resource ownership is manual; parse buffers and NAM/NAML allocations must match cleanup. Older NAM parsing can uppercase or truncate names depending on platform macros. `vms_command()` and successful `vms_progname()` return allocated strings, while fallback returns a string literal, so callers must respect ownership expectations.

## Test and Build Signals

Signals include directory enumeration on VMS, case-insensitive filesystem behavior, recursive make command construction, correct name extraction for ODS2 and ODS5 specs, and builds with and without `HAVE_VMSDIR_H` or `NAML$C_BID`.
