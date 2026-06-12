# Research: sources/llvm-project/offload/include/ExclusiveAccess.h

## Purpose
This header provides a small RAII locking utility for protecting shared runtime data structures with exclusive access.

## Important APIs and Data Structures
`ProtectedObj<Ty>` owns a `Ty Obj` and a `std::mutex Mtx`. `Accessor<Ty>` locks the associated mutex on construction, unlocks on destruction, supports move construction, deletes copy construction, and provides `operator*` and `operator->`.

## Control Flow
Callers request `getExclusiveAccessor()`, which either returns a default non-owning accessor or an accessor that locks immediately. Access continues until the accessor is destroyed or `destroy()` is called, at which point the mutex is released and the pointer is nulled.

## Dependencies
The header uses standard C++ mutex, assert, integer, and size support. It has no LLVM dependency.

## Integration Points
`PluginManager` uses `ProtectedObj` for the device container. `MappingInfoTy` uses it for the host-data-to-target mapping set. It provides a common locking idiom across offload runtime data structures.

## Risks
The accessor is non-recursive and has no ownership checks beyond assertions; double-locking the same mutex on one thread can deadlock. `destroy()` leaves a default-like accessor that will assert if dereferenced.

## Test and Build Signals
Compile-time coverage comes from all users of `Accessor` and `ProtectedObj`. Threaded offload tests that register images, modify mapping tables, or initialize devices exercise its correctness indirectly.
