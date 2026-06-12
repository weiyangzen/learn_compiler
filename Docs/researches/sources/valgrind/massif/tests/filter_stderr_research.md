# Research: sources/valgrind/massif/tests/filter_stderr

## Purpose
This shell filter normalizes Massif stderr output before regression comparison.

## Important APIs and Data Structures
- Uses `dirname`, a shared `filter_stderr_basic`, `sed`, and `perl`.
- Removes tool banner lines and platform-only allocator function names.

## Control Flow
- Locates its directory and invokes `../../tests/filter_stderr_basic`.
- Deletes the Massif banner and following copyright line.
- Filters AIX-only `*_common` allocator names and Darwin-only `malloc_zone_*` allocator names.

## Dependencies
- Depends on POSIX shell, Perl, sed, and shared Valgrind test filters.

## Integration Points
- Used by Massif `.vgtest` files to make stderr comparisons robust across platforms.

## Risks
- Platform-specific filtering can lag behind changes to default allocation-function lists.
- Removing banner text means version/copyright output is not validated by these tests.

## Test/Build Signals
- Passing stderr comparisons should focus on Massif diagnostics and exclude known platform noise.
