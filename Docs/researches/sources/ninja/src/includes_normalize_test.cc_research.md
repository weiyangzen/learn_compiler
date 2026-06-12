# Research: sources/ninja/src/includes_normalize_test.cc

## Purpose

Tests Windows include path normalization behavior across relative paths, case, drive letters, and path length boundaries.

## Important APIs/Data Structures

Uses helpers `GetCurDir`, `NormalizeAndCheckNoError`, and `NormalizeRelativeAndCheckNoError` around `IncludesNormalize`.

## Control Flow

Tests normalize dot and dot-dot components, relativize against different bases, preserve/compare case appropriately, avoid relativizing across drives, reject too-long paths, and handle exactly `_MAX_PATH` cases.

## Dependencies

Depends on `includes_normalize.h`, `string_piece_util.h`, `test.h`, `util.h`, `<direct.h>`, and Windows path constants.

## Integration Points

Protects MSVC include dependency handling from path spelling changes that would produce duplicate or missing dependency nodes.

## Risks

Coverage is Windows-only and depends on current working directory shape and `_MAX_PATH` behavior.

## Test/Build Signals

Run in Windows unit test builds; signals are exact normalized path strings and expected error substrings.
