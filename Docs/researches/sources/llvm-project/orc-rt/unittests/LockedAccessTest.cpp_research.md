# Research: sources/llvm-project/orc-rt/unittests/LockedAccessTest.cpp

## Purpose
Tests RAII locked access wrappers for reading, writing, and callback-based access to protected values.

## Important APIs and Data Structures
Uses `LockedAccess`, mutexes, threads, type traits, and a templated `Foo` test object.

## Control Flow
Tests arrow and dereference operators, const correctness, `withRef` read/write/return behavior, multi-statement access, lock ownership during access, and cross-thread protection.

## Dependencies
Depends on `LockedAccess.h`, GoogleTest, `<mutex>`, `<thread>`, and type traits.

## Integration Points
Protects concurrency helper semantics used where ORC-RT needs scoped synchronized access to shared state.

## Risks
Risks include returning references beyond lock lifetime, constness holes, and locks not actually held for operator-based access.

## Test and Build Signals
Signals are passing `LockedAccessTest.*` cases, including the threaded protection test.
