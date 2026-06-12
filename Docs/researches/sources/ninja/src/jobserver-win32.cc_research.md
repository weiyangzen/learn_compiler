# Research: sources/ninja/src/jobserver-win32.cc

## Purpose

Implements the Windows named semaphore client for GNU Make jobserver integration.

## Important APIs/Data Structures

Defines `Win32JobserverClient` with `TryAcquire`, `Release`, `InitWithSemaphore`, `IsValid`, implicit-slot tracking, and a semaphore `HANDLE`.

## Control Flow

Initialization opens a named semaphore. Acquisition returns the implicit slot once, then performs zero-timeout `WaitForSingleObject`; release restores implicit state or calls `ReleaseSemaphore` for explicit slots.

## Dependencies

Depends on Windows semaphore APIs, `jobserver.h`, and `util.h` for error strings.

## Integration Points

Created through `Jobserver::Client::Create` when native makeflags specify semaphore mode, integrating Ninja scheduling with a parent Windows jobserver.

## Risks

The explicit token value is synthetic because semaphores do not carry bytes. Double-releasing the implicit slot asserts, while release errors for explicit slots are ignored.

## Test/Build Signals

Build signal is Windows compilation; runtime signal is successful semaphore open and nonblocking acquire/release behavior.
