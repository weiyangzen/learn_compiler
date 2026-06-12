# Research: sources/uclibc-ng/extra/config/lxdialog/check-lxdialog.sh

## Purpose
This shell script probes ncurses availability for building the `lxdialog` menuconfig UI. It emits compiler flags, linker flags, or performs a compile/link check depending on the option.

## Important APIs/Data Structures
The public command modes are `-check`, `-ccflags`, `and -ldflags. Internal functions are ldflags`, `ccflags`, `check`, `and usage. The script uses $cc to hold the compiler command passed by the caller and .lxdialog.tmp` as a temporary executable.

## Control Flow
Argument parsing selects one mode. `-ccflags` checks common ncurses include locations and prints `CURSES_LOC` plus include/wide-character flags. `-ldflags` first asks `pkg-config` for `ncursesw` or `ncurses`, then falls back to compiler library lookup. `-check` compiles a minimal program including `CURSES_LOC` and exits with a diagnostic if headers or libraries are missing.

## Dependencies
It requires `/bin/sh`, a C compiler, optional `pkg-config`, and installed curses/ncurses headers and libraries. The caller must pass compiler options to `-check` or `-ldflags`.

## Integration Points
The Kconfig build invokes this script to decide how to compile and link the `lxdialog` objects used by `mconf.c`.

## Risks
Hard-coded `/usr/include` probes can miss nonstandard installations unless compiler flags are supplied. Temporary file cleanup is trap-based and uses a fixed relative prefix. The case pattern for unknown options is quoted as `"*"`, so shell wildcard fallback behavior is not used as intended.

## Test/Build Signals
Useful checks are running `-ccflags`, `-ldflags cc`, `and -check cc $(script -ccflags) $(script -ldflags cc). A successful make menuconfig` build confirms the emitted flags are sufficient.
