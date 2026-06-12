# Research: sources/valgrind/helgrind/tests/filter_stderr_solaris

## Purpose
This Perl filter normalizes Solaris and Illumos Helgrind stderr. It maps Solaris thread/synchronization names to POSIX pthread names and removes redundant libc frames that differ from Linux-style expected output.

## Important APIs/Data Structures
The script uses regex substitutions and a `%regex` mapping from Solaris names such as `cond_wait`, `mutex_lock`, and `rw_unlock` to canonical pthread names. It also normalizes an arena-size phrase for `free_is_write`.

## Control Flow
As a Perl `-p` filter, it processes each line implicitly. It first rewrites direct pthread names, removes selected libc frames, applies name mapping when a line is not already a pthread/WRK frame, and then normalizes a known Illumos arena-size difference.

## Dependencies
It depends on Perl and on the surrounding `filter_stderr` pipeline to call it only for Solaris.

## Integration Points
`filter_stderr` invokes this file when `os_test solaris` succeeds. It supports expected stderr reuse for condition variables, mutexes, rwlocks, and `free_is_write`.

## Risks
Line-local substitutions cannot reason about full stack context, so unexpected mixed naming can be partially normalized. The arena-size replacement is specific to one diagnostic shape.

## Test/Build Signals
Stable Solaris/Illumos stderr comparisons for Helgrind intercept tests show the mappings remain correct.
