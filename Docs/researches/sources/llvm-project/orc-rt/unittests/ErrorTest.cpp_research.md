# Research: sources/llvm-project/orc-rt/unittests/ErrorTest.cpp

## Purpose
Exercises the core C++ ORC-RT `Error` and `Expected` semantics.

## Important APIs and Data Structures
Uses `Error`, `Expected<T>`, `StringError`, `ErrorExtends`, `handleErrors`, `consumeError`, `cantFail`, `ErrorAsOutParameter`, custom error subclasses, and reference/covariance cases.

## Control Flow
Tests cover checked vs unchecked success/failure, handler selection and shadowing, error re-return, string errors, expected success and failure modes, reference expected values, nested expected/error cases, covariance, and death behavior for unhandled failures.

## Dependencies
Depends on `Error.h` and GoogleTest.

## Integration Points
This is the main behavioral safety net for the error model used by every executor service and SPS wrapper.

## Risks
Risks include changing checked-error invariants, breaking handler type deduction, losing failure ownership, or weakening death-test protections for unchecked errors.

## Test and Build Signals
Signals are passing `ErrorTest.*` and `Error.*` cases, including configured death tests.
