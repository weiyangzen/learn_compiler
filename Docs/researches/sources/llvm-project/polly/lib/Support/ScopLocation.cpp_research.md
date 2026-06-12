# Research: sources/llvm-project/polly/lib/Support/ScopLocation.cpp

## Purpose

`ScopLocation.cpp` extracts source-location information for a detected region. It reports a filename and line range that can be used in diagnostics or SCoP reporting.

## Important APIs and Data Structures

- `polly::getDebugLocation(const Region *R, unsigned &LineBegin, unsigned &LineEnd, std::string &FileName)` is the only implemented API.
- It uses `Region::blocks()`, `Instruction::getStableDebugLoc`, `DebugLoc`, and `DIScope`.

## Control Flow

The function initializes `LineBegin` to `-1` and `LineEnd` to `0`, walks every basic block and instruction in the region, skips instructions without debug locations, records the first filename observed, and updates the minimum and maximum debug line numbers.

## Dependencies

The file depends on `polly/Support/ScopLocation.h`, LLVM `RegionInfo`, and debug info metadata types. It does not depend on broader Polly analysis state.

## Integration Points

SCoP diagnostics and reporting can call this helper to attach a rough source location to a region. It complements detection diagnostics by deriving location data directly from LLVM debug metadata.

## Risks

If a region has no debug locations, `LineBegin` remains the unsigned representation of `-1`, which callers must understand as "unset". The filename is taken from the first debug scope only, even if a region spans inlined code or multiple files. The function casts the debug scope to `DIScope`, so it assumes stable debug locations provide an appropriate scope object.

## Test and Build Signals

Tests should cover regions with no debug info, a single source line, multiple line numbers, and mixed debug scopes. Build signals are minimal: compatibility with LLVM debug metadata and `getStableDebugLoc`.
