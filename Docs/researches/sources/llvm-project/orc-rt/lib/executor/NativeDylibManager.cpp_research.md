# Research: sources/llvm-project/orc-rt/lib/executor/NativeDylibManager.cpp

## Purpose
Implements a session service that loads, unloads, and looks up symbols in native dynamic libraries.

## Important APIs and Data Structures
Key APIs are `NativeDylibManager::Create`, `load`, `unload`, `lookup`, `onDetach`, and `onShutdown`, plus internal load-info records with ordinal and refcount.

## Control Flow
Create registers an instance pointer and wrapper interface symbols. Load calls platform `dlopen`-style APIs, records ordinal/refcount under a mutex, and returns the handle. Unload validates and decrements refcounts. Lookup validates a live handle before calling platform symbol lookup. Shutdown unloads handles in reverse load order.

## Dependencies
Depends on `NativeDylibManager.h`, `Session.h`, sorting/string streams, and platform `Unix/NativeDylibAPIs.inc` on Linux/Apple.

## Integration Points
Used as a `Session` service and exposed remotely through NativeDylibManager SPSCI wrappers. Tests load `NativeDylibManagerTestLib` and call exported symbols.

## Risks
Risks include refcount mismatches, closing unrecognized or already-closed handles, platform `dlopen` semantics differences, and shutdown ordering bugs for dependent libraries.

## Test and Build Signals
Signals are NativeDylibManager and NativeDylibManagerSPSCI tests covering create, load/unload, nonexistent libraries, duplicate loads, lookups, and bad handles.
