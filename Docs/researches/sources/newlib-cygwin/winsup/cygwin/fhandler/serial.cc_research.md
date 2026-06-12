# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/serial.cc

## Purpose

This file implements `fhandler_serial`, Cygwin's POSIX-style serial/COM-port file handler. It maps reads, writes, termios attributes, modem-control ioctls, flow control, flush, drain, and break operations onto Win32 communications APIs.

## Important APIs and Data Structures

- `fhandler_serial::raw_read(void *ptr, size_t& ulen)` performs overlapped serial reads while honoring nonblocking mode and termios `VMIN`/`VTIME`.
- `fhandler_serial::raw_write(const void *ptr, size_t len)` wraps overlapped `WriteFile` and maps signal/cancel/error cases to POSIX return values.
- `open`, `init`, `tcsendbreak`, `tcdrain`, `tcflow`, `tcflush`, `tcsetattr`, and `tcgetattr` implement the termios/device control surface.
- `ioctl` handles `TCFLSH`, `TIOCMGET`, `TIOCMSET`, `TIOCMBIS`, `TIOCMBIC`, `TIOCCBRK`, `TIOCSBRK`, `TIOCINQ`, `TIOCGWINSZ`, and delegates unknown commands.
- Win32 data structures used heavily include `DCB`, `COMMTIMEOUTS`, `COMSTAT`, and `OVERLAPPED`.
- Handler state includes `vmin_`, `vtime_`, cached `rts`/`dtr` bits, binary-mode flags, and `pgrp_`.

## Control Flow

Opening delegates to `fhandler_base::open`, sets receive masks and timeouts, and optionally resets the COM port to a 9600-8-N-1 baseline with no flow control. Reads first inspect the input queue with `ClearCommError`, derive a read size from nonblocking state and `VMIN`, issue an overlapped `ReadFile`, and wait through `cygwait` so signals and thread cancellation map into POSIX behavior. Writes similarly issue overlapped `WriteFile`, wait unless nonblocking semantics allow immediate completion, abort transmission on signals/cancellation, and report partial or failed writes.

`tcsetattr` translates POSIX termios to a `DCB`: baud rates, character size, stop bits, parity, software/hardware flow control, DTR/RTS handling, DSR sensitivity, binary mode, and error handling. It then configures `COMMTIMEOUTS` from the canonical `VMIN`/`VTIME` rules. `tcgetattr` performs the reverse mapping from `DCB` state to termios flags and cached `vmin_`/`vtime_`.

## Dependencies

The implementation depends on Cygwin fhandler, errno, process, signal, security, path, and wait infrastructure. It uses Windows serial APIs and constants from `<devioctl.h>` and `<ntddser.h>`, plus Win32 calls such as `GetCommState`, `SetCommState`, `SetCommTimeouts`, `ClearCommError`, `ReadFile`, `WriteFile`, `PurgeComm`, `EscapeCommFunction`, `DeviceIoControl`, and `GetCommModemStatus`.

## Integration Points

`fhandler_serial` is used for Cygwin serial device nodes and integrates with the termios layer, POSIX `read`/`write`, process cancellation/signals through `cygwait`, and ioctl consumers such as terminal configuration tools. It delegates unsupported ioctls to `fhandler_base`, and its `init` path reopens inherited handles using access flags inferred from Windows generic access bits.

## Risks

Serial behavior is sensitive to exact `VMIN`/`VTIME` timeout translation; mismatches can produce blocking, timeout, or partial-read surprises. The code has many device-driver-dependent branches where Windows APIs may return inconsistent errors or unsupported baud/control states. Some unsupported POSIX semantics are explicit, such as `FIONREAD` returning `ENOTSUP` while `TIOCINQ` is supported. Cached RTS/DTR state is used as fallback when `IOCTL_SERIAL_GET_DTRRTS` fails, which can drift from hardware state.

## Test and Build Signals

Build coverage should validate availability of Win32 serial headers, termios speed constants, and Cygwin wait/signal helpers. Runtime tests require real or virtual COM ports and should cover open defaults, nonblocking reads with no input, `VMIN`/`VTIME` combinations, interrupted reads/writes, baud and parity mappings, software and hardware flow control, modem-line get/set ioctls, break handling, drain/flush, and `tcgetattr` round trips after `tcsetattr`.
