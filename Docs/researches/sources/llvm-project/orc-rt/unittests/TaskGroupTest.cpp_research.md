# Research: sources/llvm-project/orc-rt/unittests/TaskGroupTest.cpp

## Purpose
Tests `orc_rt::TaskGroup` close/completion semantics and `TaskGroup::Token` RAII behavior under copy, move, assignment, direct API use, and concurrency.

## Important APIs/data structures
Uses `TaskGroup::Create`, `addOnComplete`, `close`, `acquireToken`, `releaseToken`, and `TaskGroup::Token`. Tests track callbacks with booleans, counters, atomics, and thread vectors.

## Control flow
Single-threaded tests acquire tokens, close groups, release tokens, and assert callbacks run only after closure plus zero outstanding tokens. Assignment tests verify releasing old groups and acquiring new groups. Concurrency tests repeatedly acquire tokens, close from another thread, and register callbacks while closing.

## Dependencies
Depends on `orc-rt/TaskGroup.h`, GoogleTest, atomics, chrono, threads, and vectors.

## Integration points
Task groups gate session-managed code in `SessionTest.cpp`; shutdown waits for outstanding tokens before completing service shutdown.

## Risks
Reference-count correctness and callback-once guarantees are concurrency-sensitive. Self-assignment and self-move tests protect against subtle RAII regressions.

## Test/build signals
Passing indicates closed groups reject new tokens, callbacks run exactly once, tokens keep groups alive, and the direct acquire/release API matches RAII behavior.
