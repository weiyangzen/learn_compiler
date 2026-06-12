# Research: sources/valgrind/massif/tests/filter_new_aligned

## Purpose
This shell filter normalizes Massif output for aligned C++ `operator new` tests whose timings, percentages, and allocator slop vary by platform.

## Important APIs and Data Structures
- Uses a pipeline of `../../tests/filter_addresses`, `sed`, and `awk`.
- Rewrites specific graph axis, snapshot table, and percentage lines.

## Control Flow
- First filters addresses using shared Valgrind test filtering.
- Replaces variable peak graph percentages and time-axis values with placeholders.
- Matches snapshot rows by index and useful heap size, replacing variable total/admin/time columns with `XXX`.
- Normalizes selected percentage prefixes.

## Dependencies
- Depends on POSIX shell, `sed`, `awk`, and the shared `filter_addresses` script.
- Tied to expected output layout for the aligned-new regression.

## Integration Points
- Supports `overloaded-new` or aligned new tests where allocator overhead is unstable but logical useful heap should remain checked.

## Risks
- The filter is highly coupled to snapshot numbers and byte totals; legitimate output layout changes require filter updates.
- Over-normalization can hide admin-byte regressions while preserving useful-byte checks.

## Test/Build Signals
- Passing filtered output should retain stable useful heap milestones for aligned allocations while ignoring platform-specific noise.
