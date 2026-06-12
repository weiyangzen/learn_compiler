# Research: sources/llvm-project/orc-rt/include/orc-rt/LockedAccess.h

## Purpose
Provides a temporary RAII wrapper for locked access to an object.

## Important APIs/Data Structures
`LockedAccess<T, LockT, MutexT>` stores a lock object and reference to protected data. It offers rvalue-qualified `operator*`, `operator->`, and `with_ref` overloads. A deduction guide defaults to `std::scoped_lock`.

## Control Flow
Construction locks the mutex through `LockT`; destruction unlocks through RAII. Accessors are rvalue-qualified to discourage storing the guard. `with_ref` runs a callable while the lock is held.

## Dependencies
Depends on `<mutex>` and `<utility>`.

## Integration Points
Used by classes that want to return short-lived locked access to internal state, including session-like coordination structures.

## Risks
Returned references or pointers can outlive the temporary if the caller stores them, violating the documented contract. The const `with_ref` overload uses `std::as_const`, requiring the proper standard header availability through includes.

## Test/Build Signals
Compile tests should verify deduction, rvalue-only access, const and non-const `with_ref`, and mutex locking behavior.
