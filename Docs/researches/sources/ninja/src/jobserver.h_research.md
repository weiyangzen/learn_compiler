# Research: sources/ninja/src/jobserver.h

## Purpose

Declares the jobserver abstraction used to cooperate with GNU Make style parallelism limits.

## Important APIs/Data Structures

Defines `Jobserver::Slot` as a move-only implicit/explicit/invalid token, `Jobserver::Config` with mode and path, parsing functions, and abstract `Jobserver::Client` with `TryAcquire`, `Release`, optional POSIX fd accessor, and factory `Create`.

## Control Flow

Callers parse `MAKEFLAGS` into a config, create a platform client, acquire slots before launching work, hold slots while commands run, and release them afterward.

## Dependencies

Depends on fixed-width integers, memory, strings, and utility headers through implementations.

## Integration Points

Integrated with `Edge` through `Edge::job_slot_` and with scheduler code that limits command concurrency.

## Risks

Slots are move-only to prevent duplicate release, but caller discipline is still required to release every valid slot. Platform-specific modes are selected by preprocessor defaults.

## Test/Build Signals

Build signal is cross-platform compilation; runtime behavior is tested by jobserver-specific tests and exercised when Ninja runs under make jobserver environments.
