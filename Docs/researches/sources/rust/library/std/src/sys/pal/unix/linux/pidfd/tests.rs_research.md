# Research: sources/rust/library/std/src/sys/pal/unix/linux/pidfd/tests.rs

## Purpose
This file tests Linux pidfd integration with `Command`, child process extensions, signaling, and waiting.

## Important APIs and Data Structures
The tests use internal `PidFd`, `CommandExt::create_pidfd`, `ChildExt::pidfd` and `into_pidfd`, raw fd inspection, `ExitStatusExt`, and `assert_matches!`.

## Control Flow
`test_command_pidfd` probes pidfd support, spawns commands with pidfd creation enabled or disabled, checks `FD_CLOEXEC`, validates exit code and signal handling, and exercises the fork/exec path via `pre_exec`. `test_pidfd` skips if pidfds are unsupported, converts a child into a pidfd, verifies nonblocking wait, kills twice, waits, checks repeated wait behavior across kernel versions, and checks killing an already-dead child returns `ESRCH`. `probe_pidfd_support` attempts to open a pidfd for the current process.

## Dependencies
The file depends on Linux process extension traits, Unix process extension traits, `libc`, `Command`, and the parent `PidFd`.

## Integration Points
These tests validate the public Linux process extension behavior backed by `sys::pal::unix::linux::pidfd`.

## Risks
The tests depend on external programs such as `false`, `sleep`, and `echo`, and on kernel pidfd feature availability. Expected behavior varies across kernel versions, so several branches intentionally accept older-kernel errors.

## Test and Build Signals
The two `#[test]` functions provide runtime regression coverage on Linux hosts with appropriate kernel support.
