# Research: sources/newlib-cygwin/winsup/cygwin/binmode.c

## Purpose

`binmode.c` provides a premain hook that forces the process default file mode to binary by updating `_fmode`.

## Important APIs/Data Structures

- `cygwin_premain0(argc, argv, myself)` is the startup hook.
- External `_fmode` stores the default file translation mode.
- Uses `O_TEXT` and `O_BINARY` bit flags.

## Control Flow

Startup calls `cygwin_premain0` if this object is linked. The hook clears `O_TEXT` from `_fmode` and sets `O_BINARY`, ignoring all premain arguments.

## Dependencies

- `winlean.h` for minimal runtime declarations.
- `<sys/fcntl.h>` for mode flags.
- `<sys/cygwin.h>` for `struct per_process`.

## Integration Points

- Selected by linking mode libraries and forced into the CRT path by `crt0.c`'s dead references.
- Affects default translation for files opened without explicit text/binary flags.

## Risks

- Process-wide behavior changes can surprise code expecting text-mode default newline translation.
- There is no per-descriptor override here; later opens must specify flags if they need text behavior.

## Test/Build Signals

- Build should expose `cygwin_premain0`.
- Runtime tests can open files without explicit `O_TEXT`/`O_BINARY` and verify binary newline behavior.
- Link selection should be checked against `automode.c` and other premain providers.
