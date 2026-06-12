# Research: sources/llvm-project/orc-rt/include/orc-rt/NativeDylibManager.h

## Purpose
Declares a session service for loading, unloading, and looking up symbols in native dynamic libraries.

## Important APIs/Data Structures
`NativeDylibManager` derives from `Service`. Public async APIs are `load`, `unload`, and `lookup`, each using move-only completion callbacks. Internal `LoadInfo` tracks ordinal and reference count in `LoadInfos` under a mutex.

## Control Flow
The header declares async service methods and lifecycle hooks. Loaded libraries not manually unloaded are documented to unload during shutdown in LIFO order.

## Dependencies
Depends on `BootstrapInfo.h`, `Service.h`, `sps-ci/NativeDylibManagerSPSCI.h`, mutexes, and unordered maps.

## Integration Points
Created through `Create(Session&, SimpleSymbolTable&)` or `Create(Session&, BootstrapInfo&)`, adding controller interface symbols to bootstrap data. Owned by `Session` as a service.

## Risks
Correctness depends on implementation maintaining ref counts and LIFO unload order under concurrent requests. Raw `void *` handles are platform-specific and must not outlive the manager/session lifecycle.

## Test/Build Signals
Runtime tests should load known libraries, look up symbols, unload handles, and verify shutdown cleanup.
