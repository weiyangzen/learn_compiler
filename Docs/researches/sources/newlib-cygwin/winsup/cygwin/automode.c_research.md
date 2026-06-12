# Research: sources/newlib-cygwin/winsup/cygwin/automode.c

## Purpose

`automode.c` provides a premain hook that configures Cygwin per-file mode defaults. It makes default reads text-mode and default writes binary-mode through the `CW_PERFILE` internal control path.

## Important APIs/Data Structures

- `cygwin_premain0(argc, argv, myself)` is the exported premain hook.
- Static `struct __cygwin_perfile pf[]` contains two default entries and a null terminator.
- Entries use `O_RDONLY | O_TEXT` and `O_WRONLY | O_BINARY`.
- `cygwin_internal(CW_PERFILE, pf)` installs the table.

## Control Flow

When the object is linked in, startup calls `cygwin_premain0`. The function ignores its arguments, builds a static per-file table, and passes it to `cygwin_internal`.

## Dependencies

- `winlean.h` for lean Windows/Cygwin startup declarations.
- `<sys/fcntl.h>` for `O_TEXT`, `O_BINARY`, and access mode flags.
- `<sys/cygwin.h>` for `struct per_process`, `struct __cygwin_perfile`, `cygwin_internal`, and `CW_PERFILE`.

## Integration Points

- Intended to be pulled in by startup/linker selection, similar to `binmode.c`.
- Runs before user `main` through Cygwin's premain mechanism.
- Affects file mode policy used by Cygwin file descriptor initialization and open handling.

## Risks

- The empty-string patterns are broad defaults; incorrect link selection changes process-wide text/binary behavior.
- There is no error checking around `cygwin_internal`.
- It declares `_fmode` but does not use it, so behavior depends entirely on `CW_PERFILE`.

## Test/Build Signals

- Build should produce a `cygwin_premain0` symbol without warnings from unused parameters.
- Runtime tests should confirm default read/write newline conversion behavior when this object is linked.
- Link-order tests should ensure this hook is the one selected when automode is requested.
