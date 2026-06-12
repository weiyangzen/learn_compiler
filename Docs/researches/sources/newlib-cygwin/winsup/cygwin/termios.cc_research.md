# Research: sources/newlib-cygwin/winsup/cygwin/termios.cc

## Purpose

This file implements Cygwin's termios-facing libc APIs by validating descriptors and delegating terminal-specific behavior to the active `fhandler`. It also provides baud-rate helpers, raw-mode setup, and window-size wrappers.

## Important APIs and Data Structures

- Terminal control: `tcsendbreak`, `tcdrain`, `tcflush`, `tcflow`, `tcsetattr`, `tcgetattr`.
- Process-group/session terminal calls: `tcgetpgrp`, `tcgetsid`, `tcsetpgrp`.
- Speed accessors and mutators: `cfgetospeed`, `cfgetispeed`, `cfsetospeed`, `cfsetispeed`, `cfsetspeed`.
- Raw-mode helper: `cfmakeraw`.
- Window-size wrappers: `tcgetwinsize`, `tcsetwinsize`.
- `setspeed(speed_t &set_speed, speed_t from_speed)` validates supported Cygwin baud constants.
- `speed_struct speeds[]` maps numeric baud rates to internal `B*` constants for Linux-compatible `cfsetspeed`.

## Control Flow

Most terminal operations acquire a descriptor with `cygheap_fdget`, reject invalid descriptors, require `is_tty()` where POSIX demands a terminal, perform background process checks when output-affecting operations may need `SIGTTOU`, and delegate to the corresponding `fhandler` method.

`tcsetattr` has explicit signal-aware retry behavior. It preserves errno across background checks, calls `_my_tls.call_signal_handler()` after `bg_signalled`, and retries if the signal handler indicates work should continue. On a clean `bg_ok`, it calls `cfd->tcsetattr` only if the fd remains open.

Speed functions are mostly structure-level helpers. `setspeed` accepts a fixed list of supported baud constants and sets `EINVAL` for unknown values. `cfsetspeed` first maps numeric rates like `9600` to `B9600`, then sets output and input speed together. `cfmakeraw` clears input, output, local, and character-size/parity flags and forces `CS8`.

Window-size calls are thin wrappers around `ioctl(TIOCGWINSZ)` and `ioctl(TIOCSWINSZ)`.

## Dependencies

- Cygwin descriptor and terminal handler infrastructure: `cygheap_fdget`, `fhandler`, `bg_check`, and fhandler termios methods.
- Cygwin runtime state: `_my_tls`, `cygheap`, errno helpers, and debug macros.
- POSIX terminal constants and structures from the surrounding Cygwin headers.
- `ioctl` and `TIOCGWINSZ`/`TIOCSWINSZ` for window-size operations.

## Integration Points

This file is the public termios ABI layer; actual console, pty, serial, or tty behavior lives under the `fhandler` implementations. Background job-control behavior integrates with Cygwin signal/TLS handling through `bg_check` and `_my_tls.call_signal_handler`.

It also keeps compatibility with systems that expect real exported functions for `cfget*` and `cfset*` by undefining potential macros before defining the functions.

## Risks

- `tcsetattr` logs fields from `t` after the operation. If callers pass a null pointer and lower layers do not fault first, the debug print would dereference it.
- Background process and signal retry behavior is subtle; changing `bg_check` handling could affect job-control semantics.
- Supported baud rates are hard-coded. New serial rates require additions both to `setspeed` and the numeric conversion table.
- Some functions, such as `tcgetpgrp` and `tcgetsid`, delegate without an explicit `is_tty()` check in this wrapper, so correctness depends on fhandler implementations.

## Test and Build Signals

Tests should cover invalid fds, non-tty fds returning `ENOTTY`, valid tty delegation, background `SIGTTOU` behavior, `tcflush` invalid queue values, all accepted baud constants, rejected baud values, numeric `cfsetspeed`, `cfmakeraw` flag mutations, and window-size ioctl wrappers. Build signals include successful exported termios symbols even when headers define speed helpers as macros.
