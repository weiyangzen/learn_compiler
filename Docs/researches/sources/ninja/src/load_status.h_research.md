# Research: sources/ninja/src/load_status.h

## Purpose
Defines the common tri-state result used by log and file-loading components.

## Important APIs/Data Structures
- `LOAD_ERROR` for failed load attempts.
- `LOAD_SUCCESS` for valid loaded content.
- `LOAD_NOT_FOUND` for absent optional files.

## Control Flow
This header contains no executable logic; it provides a shared enum for callers that need to distinguish missing files from malformed or unreadable files.

## Dependencies
No includes or project dependencies.

## Integration Points
`ninja.cc` consumes this enum when opening build and deps logs, treating `LOAD_NOT_FOUND` as acceptable for initial runs and `LOAD_ERROR` as fatal.

## Risks
The enum is intentionally coarse; callers must carry detailed error strings separately. Confusing not-found with load-error would change startup behavior for fresh build directories.

## Test/Build Signals
Indirectly exercised by log-opening paths and tools such as recompact/restat that branch on missing logs.
