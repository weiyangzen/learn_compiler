# Research: sources/valgrind/memcheck/tests/linux/Makefile.am

## Purpose
- Automake test manifest and build recipe for Linux Memcheck tests.
- File type: automake manifest; approximate size: 166 lines.

## Important APIs/Data Structures
- Referenced test/build artifacts: `aligned_alloc.vgtest`, `aligned_alloc.stderr.exp`, `brk.stderr.exp`, `brk.vgtest`, `bug480706.vgtest`, `bug420682_1.vgtest`, `bug420682_2.stderr.exp`, `bug420682_2.vgtest`, `capget.vgtest`, `capget.stderr.exp`, `debuginfod-check.stderr.exp`, `debuginfod-check.vgtest`, `debuginfod-check.pl`, `dlclose_leak-no-keep.stderr.exp`, `dlclose_leak-no-keep.vgtest`, `dlclose_leak.stderr.exp`, `dlclose_leak.vgtest`, `ioctl_procmap_query.stdout.exp`, `ioctl_procmap_query.vgtest`, `ioctl-tiocsig.vgtest`, `lsframe1.vgtest`, `lsframe1.stderr.exp`, `lsframe2.vgtest`, `lsframe2.stderr.exp`.

## Control Flow
- Automake variables collect test programs, scripts, expected outputs, and conditional entries; the generated build system then compiles or distributes those artifacts.
- Conditional fragments gate Linux-only and architecture-sensitive tests so unsupported hosts skip them.

## Dependencies
- Linux libc/kernel ABI and Linux-only test runner.

## Integration Points
- Linux-specific Memcheck regression directory.
- Automake/Dejagnu-style testsuite build integration.
- references Valgrind test descriptors or expected-output artifacts.

## Risks
- host/kernel sensitivity because the tested interfaces are Linux-specific.
- process-control behavior can be timing- or environment-sensitive.
- asynchronous event timing can cause fragile expectations if wrappers or scheduler behavior change.
- manifest drift can silently omit or misclassify tests in generated build files.

## Test/Build Signals
- consumed by Automake to enumerate Linux-only test programs, scripts, expected outputs, and generated tests.
