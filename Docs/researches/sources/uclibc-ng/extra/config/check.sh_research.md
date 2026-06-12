# Research: sources/uclibc-ng/extra/config/check.sh

## Purpose

`sources/uclibc-ng/extra/config/check.sh` is the host compiler feature probe for gettext support.

## Important APIs and Data Structures

a shell heredoc compiling a tiny C program that includes `<libintl.h>` and calls `gettext("")`

## Control Flow

executes the compiler command passed as arguments with `-x c -o /dev/null -`; on failure it prints `-DKBUILD_NO_NLS` for host C flags

## Dependencies

depends on `/bin/sh`, the host compiler, standard headers, and optional gettext/libintl availability

## Integration Points

is invoked from `Makefile.kconfig` to decide whether Kconfig tools should compile without native language support

## Risks

compiler arguments must be quoted correctly by callers; false negatives disable NLS even when available

## Test and Build Signals

running `CONFIG_SHELL=sh extra/config/check.sh $(HOSTCC) $(HOSTCFLAGS)` should print either nothing or `-DKBUILD_NO_NLS`
