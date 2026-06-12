# Research: sources/ninja/src/jobserver_test.cc

## Purpose
Exercises Ninja's GNU Make jobserver integration through the public `Jobserver` API. It validates slot ownership semantics, `MAKEFLAGS` parsing, null-client behavior, and platform-specific token clients.

## Important APIs/Data Structures
- `Jobserver::Slot` validity, implicit/explicit classification, move assignment, and explicit byte values.
- `Jobserver::Config` mode selection for none, pipe, POSIX FIFO, and Win32 semaphore forms.
- `Jobserver::ParseMakeFlagsValue`, `ParseNativeMakeFlagsValue`, and `Jobserver::Client::Create`.
- Test helpers `ScopedTestFd` and `ScopedSemaphoreHandle` own OS handles in platform branches.

## Control Flow
The tests first cover pure value semantics, then parse many `MAKEFLAGS` spellings including dry-run suppression, `-j`, FIFO, semaphore, pipe, and malformed descriptors. Platform tests create an actual semaphore or FIFO, acquire the implicit slot first, drain explicit slots, and verify empty pools.

## Dependencies
Depends on `jobserver.h`, `test.h`, and OS headers for file descriptors, FIFOs, semaphores, and handle cleanup.

## Integration Points
These tests protect `ninja.cc` jobserver setup and `real_command_runner.cc` token-aware scheduling by asserting the client contract they consume.

## Risks
Platform branches can hide regressions on non-host systems. FIFO tests rely on kernel FIFO behavior and temporary-directory isolation. Parser tests must stay aligned with GNU Make flag syntax changes.

## Test/Build Signals
Run the Ninja unit test binary on POSIX and Windows. Useful signals include successful token round-trips, explicit parse errors for unsupported native modes, and no leaked handles or descriptors.
