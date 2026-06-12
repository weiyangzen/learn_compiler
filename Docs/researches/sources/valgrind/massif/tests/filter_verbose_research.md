# Research: sources/valgrind/massif/tests/filter_verbose

## Purpose
This shell filter extracts and normalizes verbose Massif diagnostics for `-v` regression tests.

## Important APIs and Data Structures
- Uses the local `filter_stderr`, then `sed`.
- Replaces variable ignored allocation counts and XTree statistics with ellipses.

## Control Flow
- Runs baseline stderr filtering.
- Removes debuglog prefix lines.
- Keeps only lines containing `Massif:`.
- Normalizes machine-dependent ignored heap counts and XTree/XPt counters.
- Normalizes `operator new(unsigned long` spellings to `operator new(unsigned` for comparison.

## Dependencies
- Depends on POSIX shell and sed.
- Depends on `filter_stderr` in the same directory.

## Integration Points
- Lets the suite validate verbose Massif option reporting while tolerating stack-trace and platform differences.

## Risks
- Filtering many counters reduces coverage for internal statistic regressions.
- The C++ signature normalization is specific to current expected output.

## Test/Build Signals
- Passing output should contain only stable Massif verbose lines with expected allocator/ignore function lists.
