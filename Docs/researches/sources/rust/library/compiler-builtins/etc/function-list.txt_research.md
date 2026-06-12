# Research: sources/rust/library/compiler-builtins/etc/function-list.txt

## Purpose

This generated text file is the canonical sorted list of public libm API function names for tidy and coverage checks.

## Important APIs/Data Structures

The format is a comment header followed by one function name per line, including f16, f32, f64, f128, pointer-output, Bessel, gamma, rounding, and trigonometric APIs.

## Control Flow

`update-api-list.py` rewrites or checks the file. Rust tests read it, ignore comments and blank lines, and use the names to validate marker-delimited API blocks.

## Dependencies

Dependencies are the public API discovered from libm rustdoc JSON and the base-name/type logic in the updater.

## Integration Points

It integrates with `update-api-list/tests/all.rs` and marker blocks such as benchmark registration lists.

## Risks

Any stale, unsorted, missing, or extra name can create false tidy failures or miss coverage expectations. Manual edits should be avoided.

## Test/Build Signals

Signal is successful updater `--check` and passing `tidy_lists` tests.
