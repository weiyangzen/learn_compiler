# Research: sources/valgrind/dhat/tests/filter_copy

## Purpose

`filter_copy` normalizes DHAT copy-mode stderr for regression comparison. Exact copy totals can vary because even trivial programs perform incidental copy operations, so this script fuzzes the main total line after applying the standard DHAT stderr filter.

## Important APIs/data structures

The script is a POSIX shell pipeline. It calls `./filter_stderr "$@"` and then runs `sed` with a substitution that rewrites totals matching `1,00.,... bytes in 1,0.. blocks` to the normalized form `1,000,... bytes in 1,0.. blocks`.

## Control flow

The script passes all arguments to `filter_stderr`, receives normalized DHAT output, then applies one additional substitution. The result is written to stdout for the regression harness to compare against expected output.

## Dependencies

It depends on the sibling `filter_stderr` script and `sed`. It also depends on the expected approximate range of copy-mode totals produced by `copy.c` and runtime startup behavior.

## Integration points

`Makefile.am` distributes this script via `dist_noinst_SCRIPTS`. The `copy.vgtest` descriptor is expected to reference it as the stderr filter for the copy-mode regression.

## Risks

The regular expression is intentionally narrow and assumes comma-formatted totals in a specific range. If DHAT's summary wording changes or incidental copies move outside the tolerated range, the filter will stop normalizing output. Overbroad normalization would hide real regressions, but the current expression targets only the known fuzzy copy summary.

## Test/build signals

A passing `copy` regression after filtering is the main signal. Script execution also requires executable permissions and a working relative path to `./filter_stderr` from the test directory.
