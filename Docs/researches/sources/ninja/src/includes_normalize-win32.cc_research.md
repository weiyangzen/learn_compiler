# Research: sources/ninja/src/includes_normalize-win32.cc

## Purpose

Implements Windows-specific include path normalization for compiler-discovered include paths.

## Important APIs/Data Structures

Key helpers include `InternalGetFullPathName`, `IsPathSeparator`, `SameDriveFast`, `SameDrive`, `IsFullPathName`, and methods `IncludesNormalize::AbsPath`, `Relativize`, and `Normalize`.

## Control Flow

`Normalize` canonicalizes slashes and dot segments, converts to an absolute path, checks whether the input and base are on the same drive, and either returns a relative normalized path or a cleaned absolute path for a different drive.

## Dependencies

Depends on `includes_normalize.h`, `string_piece.h`, `string_piece_util.h`, `util.h`, Windows `GetFullPathNameA`, `_splitpath`, and path length constants.

## Integration Points

Used for MSVC include dependency normalization before paths enter Ninja dependency tracking.

## Risks

Path length handling is limited by `_MAX_PATH`; different drive handling intentionally avoids relativizing. Case-insensitive comparison must match Windows filesystem expectations.

## Test/Build Signals

Covered by `includes_normalize_test.cc` for dot/dot-dot cleanup, relative bases, drive differences, case behavior, and long-path errors.
