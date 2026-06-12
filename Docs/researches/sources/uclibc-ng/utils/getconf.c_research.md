# Research: sources/uclibc-ng/utils/getconf.c

## Purpose
Implements a uClibc `getconf` utility that reports POSIX/system configuration variables through `sysconf`, `pathconf`, and `confstr`.

## Important APIs/Data Structures
- `struct conf { name, call_name, call }` maps string names to a syscall family (`SYSCONF`, `CONFSTR`, `PATHCONF`).
- Large `vars[]` table is built conditionally from available `_SC_*`, `_PC_*`, and `_CS_*` macros.
- `specs[]` maps programming environment names accepted by `-v`.
- Main helpers: `usage()` and `print_all()`.

## Control Flow
`main()` parses `-a` and optional `-v specification`, validates argument counts, handles programming environment lookups, searches `vars[]` by variable name, and invokes the appropriate libc query. `print_all()` iterates every known variable and prints name/value rows for a chosen path.

## Dependencies
Depends on `porting.h`, unistd `sysconf/pathconf/confstr`, errno, stdio, allocation, and compile-time availability of config constants.

## Integration Points
Built as both target and host utility by `utils/Makefile.in`; `GETCONF_DIR` is injected through CFLAGS but not central to the shown control flow.

## Risks
The variable table is only as complete as the host/target headers expose at compile time. `confstr()` allocation uses the returned length and errors out if a second call returns a different size. Some unsupported or indeterminate values print blank lines, matching simple getconf behavior but requiring user interpretation.

## Test/Build Signals
Tests should run `getconf -a`, common `SYSCONF` names like `ARG_MAX`, common `PATHCONF` names with a path, `CONFSTR` names like `PATH`, invalid names, invalid `-v` specs, and target vs host builds.
