# Research: sources/ninja/src/jobserver-posix.cc

## Purpose

Implements the POSIX FIFO client for GNU Make jobserver integration.

## Important APIs/Data Structures

Defines internal `IsJobserverDescriptor` and `PosixJobserverClient`, implementing `TryAcquire`, `Release`, `InitWithFifo`, `GetJobserverFD`, and cleanup in the destructor.

## Control Flow

Initialization opens the FIFO for nonblocking read and write, validates it is FIFO or character device, and stores descriptors. Acquisition returns the implicit slot once, then reads one byte. Release restores the implicit flag or writes the explicit token byte back.

## Dependencies

Depends on POSIX `open`, `read`, `write`, `close`, `fstat`, errno, fcntl flags, and `jobserver.h`/`util.h`.

## Integration Points

Created through `Jobserver::Client::Create` when parsed makeflags select POSIX FIFO mode, allowing Ninja to share parent make parallelism slots.

## Risks

Failure to release explicit tokens can starve the parent pool. If the FIFO disappears or write fails, the implementation deliberately cannot repair the pool and ignores write errors.

## Test/Build Signals

Build signal is POSIX compilation; runtime signals are successful FIFO open, valid descriptor from `GetJobserverFD`, and slot acquire/release behavior.
