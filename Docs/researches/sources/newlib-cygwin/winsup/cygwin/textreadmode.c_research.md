# Research: sources/newlib-cygwin/winsup/cygwin/textreadmode.c

## Purpose

This file provides a Cygwin premain hook that sets a process-wide per-file rule making read-only opens default to text mode. Unlike `textmode.c`, it does not directly rewrite `_fmode`; it registers a per-file mode rule through Cygwin's internal API.

## Important APIs and Data Structures

- `cygwin_premain0(int argc, char **argv, struct per_process *myself)` is the startup hook.
- `struct __cygwin_perfile pf[]` describes per-file open-mode rules.
- `cygwin_internal(CW_PERFILE, pf)` registers those rules with the Cygwin runtime.
- The rule `{"", O_RDONLY | O_TEXT}` applies a read-only text mode default using an empty path pattern.
- `_fmode` is declared but not modified in this file.

## Control Flow

At premain time, the hook builds a static two-entry per-file table: one active rule and one null terminator. It calls `cygwin_internal` with `CW_PERFILE` to install the rule. The hook ignores all startup arguments and returns without reporting errors.

## Dependencies

- `winlean.h` for lightweight runtime declarations.
- `<sys/fcntl.h>` for `O_RDONLY` and `O_TEXT`.
- `<sys/cygwin.h>` for `struct per_process`, `struct __cygwin_perfile`, `CW_PERFILE`, and `cygwin_internal`.
- Cygwin's internal per-file mode machinery.

## Integration Points

The startup symbol `cygwin_premain0` integrates this behavior into process initialization when the object is linked. The `CW_PERFILE` call feeds Cygwin's per-file open-mode system, affecting later path opens that match the empty rule pattern.

This file is related to text/binary mode handling in `syscalls.cc`, especially `_cygwin_istext_for_stdio`, `_setmode`, and `cygwin_setmode`, because those functions observe and adjust descriptor text/binary flags after files are opened.

## Risks

- The rule is broad because it uses an empty pattern. Its exact scope depends on Cygwin's per-file matcher semantics.
- The hook silently ignores failures from `cygwin_internal`; startup callers get no direct signal if the per-file rule is not installed.
- `_fmode` is declared but unused, which is intentional but could be mistaken for an incomplete direct-mode implementation.
- If multiple premain hooks install conflicting text/binary defaults, behavior depends on runtime rule ordering.

## Test and Build Signals

Tests should link this object and verify that read-only default opens are treated as text while other access modes follow their normal defaults or explicit flags. Build signals include successful resolution of `cygwin_internal`, `CW_PERFILE`, `struct __cygwin_perfile`, and the premain startup hook.
