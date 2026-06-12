# Research: sources/make/src/signame.c

## Purpose

`signame.c` provides a portable `strsignal()` fallback for systems that do not supply one. It maps signal numbers to localized human-readable names and falls back to `"Signal N"` for unknown values.

## Important APIs/Data Structures

- The file is compiled only when `HAVE_STRSIGNAL` is false.
- If the system lacks `sys_siglist`, it defines `NSIG`, `undoc`, `sys_siglist`, `num_abbrev`, `sig_table`, and `sig_table_nelts`.
- `init_sig()` registers a signal number, abbreviation, and display name.
- `signame_init()` initializes the signal-name table with all signal macros available on the platform.
- `strsignal(int sig)` is the exported fallback function.

## Control Flow

On the first `strsignal()` call, when no system `sys_siglist` variant is available, `signame_init()` fills all entries with the localized unknown-signal string and then conditionally registers known signals with `init_sig()`. `strsignal()` returns `sys_siglist[sig]` for valid signal numbers and otherwise formats the numeric fallback into a static buffer.

When the platform declares `sys_siglist`, `_sys_siglist`, or `__sys_siglist`, `strsignal()` aliases the available table rather than building its own.

## Dependencies

This file includes `makeint.h` for portability macros, signal definitions, localization via `_()`, memory helpers such as `xstrdup()`, and feature macros including `HAVE_STRSIGNAL`, `HAVE_DECL_SYS_SIGLIST`, `HAVE_DECL__SYS_SIGLIST`, and `HAVE_DECL___SYS_SIGLIST`.

## Integration Points

- Error and job-reporting code can call `strsignal()` even on platforms without a libc implementation.
- Localized signal names participate in GNU Make diagnostic output.
- The fallback depends on configure-time feature detection to avoid colliding with libc symbols.

## Risks

- `strsignal()` returns a pointer to a static numeric buffer for unknown signals, so later unknown-signal calls overwrite that text.
- `sig_table` is populated but this file does not expose a reverse lookup API; it appears reserved for compatibility or future use.
- Duplicate signal numbers such as `SIGABRT`/`SIGIOT` or `SIGCHLD`/`SIGCLD` can overwrite names depending on conditional order.
- Platform signal number ranges can exceed `NSIG`; `init_sig()` guards the display table but still records abbreviations while space remains.

## Test/Build Signals

- Build tests should cover configurations with libc `strsignal`, with declared `sys_siglist`, and with neither.
- Runtime tests should verify common signals such as `SIGINT`, `SIGTERM`, and out-of-range values.
- Localization builds should verify strings are marked and compiled through gettext tooling.
