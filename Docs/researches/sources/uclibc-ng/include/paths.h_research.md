# Research: sources/uclibc-ng/include/paths.h

## Purpose

`paths.h` centralizes conventional filesystem path constants for shells, device nodes, mail/log/database files, temporary directories, and system configuration files.

## Important APIs and Data Structures

Important macros include `_PATH_DEFPATH`, `_PATH_STDPATH`, `_PATH_BSHELL`, `_PATH_DEVNULL`, `_PATH_MOUNTED`, `_PATH_SHADOW`, `_PATH_TTY`, `_PATH_UTMP`, `_PATH_WTMP`, `and trailing-slash directory prefixes such as _PATH_DEV`, `_PATH_TMP`, `and _PATH_VARRUN. _PATH_PASSWD and _PATH_GROUP are exposed only for _LIBC`.

## Control Flow

The header has only preprocessor control flow: include guards plus `_LIBC` gating for internal passwd/group paths.

## Dependencies

It has no external includes. Consumers depend on the target filesystem layout matching the compiled constants.

## Integration Points

Integration points include libc internals, login/accounting utilities, daemon defaults, shadow-password support, and protocol headers such as `rwhod.h` that need spool directories.

## Risks

The risk is deployment mismatch. Embedded systems may relocate mail, log, utmp, or device paths, so hard-coded constants can compile correctly but point to absent runtime files.

## Test and Build Signals

Signals are include compilation and target rootfs audits confirming the defined paths exist or are intentionally stubbed.
