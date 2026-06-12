# Research: sources/rust/library/std/src/sys/process/unix/unsupported/wait_status.rs

## Purpose
Emulates traditional Unix wait-status interpretation for targets that expose Unix APIs but do not support subprocesses.

## Important APIs and Data Structures
Defines `ExitStatus { wait_status: c_int }` with `From<c_int>`, `Display`, and methods `code`, `exit_ok`, `signal`, `core_dumped`, `stopped_signal`, `continued`, and `into_raw`.

## Control Flow
The methods decode the conventional wait-status bit layout. Exit codes are read from bits 8-15 when low signal bits are zero. Signals come from low seven bits. Core dumps are bit `0x80` on signaled statuses. Stopped and continued states are recognized through `0x7f` and `0xffff`.

## Dependencies
Depends only on `c_int`, formatting, `NonZero`, and the parent module's `ExitStatusError`.

## Integration Points
Re-exported by `unsupported.rs` as the target's process `ExitStatus`. Also imported from the real Linux backend during tests to compare emulation with Linux behavior.

## Risks
The implementation intentionally mimics Linux/FreeBSD quirks for out-of-range values. Changes to match a different platform could break the "traditional Unix" compatibility goal.

## Test and Build Signals
`wait_status/tests.rs` compares emulated methods against Linux `ExitStatusExt::from_raw` over a large raw-status range.
