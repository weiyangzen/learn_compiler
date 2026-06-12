# Research: sources/valgrind/coregrind/pub_core_mach.h

## Purpose
Declares Darwin/Mach-specific initialization, memory recording, and dyld shared cache support.

## Important APIs/Data Structures
Defines `DARWIN_FAKE_MEMORY_PATH` and architecture-specific `MACH_DSC_END`. Exports `VG_(mach_init)`, `VG_(mach_record_system_memory)`, and macOS 11+ dyld cache helpers.

## Control Flow
Darwin startup initializes Mach support, records system memory after address-space setup, and loads/parses dyld shared cache entries as needed for debuginfo.

## Dependencies
Only active under `VGO_darwin`; uses Darwin version and platform macros.

## Integration Points
Connects Darwin kernel interfaces, address-space management, debuginfo loading, and shared cache symbol resolution.

## Risks
`MACH_DSC_END` is an estimate, not a discovered bound. Incorrect guesses can affect reading symbols from memory. APIs are unavailable on non-Darwin builds.

## Test/Build Signals
Darwin builds validate guards. Runtime tests should cover macOS shared cache symbol loading, system memory recording, and platform-specific address bounds.
