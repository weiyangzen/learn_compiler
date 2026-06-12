# Research: sources/valgrind/dhat/tests/filter_user_histo

## Purpose

`filter_user_histo` extracts and normalizes warning output for the user-requested histogram regression. It focuses comparison on DHAT warning lines while hiding unstable address values.

## Important APIs/data structures

The script is a shell pipeline using `./filter_stderr`, `sed`, and `grep Warning`. Its key substitution rewrites `address for user histogram request not found ...` to a stable message without the address suffix.

## Control flow

The script runs the standard DHAT stderr filter, normalizes the warning that contains an unstable heap address, then keeps only lines containing `Warning`. This produces a compact warning-only stream for expected-output comparison.

## Dependencies

It depends on the sibling `filter_stderr` script, `sed`, `grep`, and the warning strings emitted by `dh_main.c` for invalid `DHAT_HISTOGRAM_MEMORY` requests.

## Integration points

`Makefile.am` distributes this script. The `user_histo1` regression descriptor is expected to use it to validate warnings from requests for too-small, stale, or too-large blocks.

## Risks

If warning wording changes in `dh_main.c`, this filter can fail to normalize or select the intended lines. `grep Warning` drops non-warning diagnostics, so it is unsuitable for broader stderr validation.

## Test/build signals

Passing output should contain only stable DHAT warning lines. The address-not-found warning should have no hex address after filtering, allowing ASLR and allocator layout changes without breaking the test.
