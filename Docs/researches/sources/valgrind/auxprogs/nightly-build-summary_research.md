# Research: sources/valgrind/auxprogs/nightly-build-summary

## Purpose
`nightly-build-summary` is a Perl reporting tool for summarizing historical Valgrind nightly regression emails from the old GMANE archive. It extracts environment metadata, pass/fail state, and testcase failure frequencies across message ranges.

## Important APIs/Data Structures
- Command-line options include `--from`, `--to`, `--debug`, `--keep`, `--dump`, and `--readable`.
- `is_regtest_result()` detects nightly result emails by a `valgrind revision:` line.
- `get_raw_data()` parses the environment block, start date, run outcome, and failing testcase list.
- `prep_regtest_data()` derives architecture and distro names from `uname -mrs` and `Vendor version`.
- `precompute_summary_info()` computes per-date counts and failure-frequency hashes.

## Control Flow
The script fetches candidate messages over a numeric GMANE interval, filters for regression-result mails, parses each result, normalizes architecture/distro fields, groups builds by date, computes aggregate summaries, and prints either machine-oriented dump output or human-readable summaries. Debug and keep modes expose intermediate message data.

## Dependencies
It depends on Perl, `LWP::Simple`, `Getopt::Long`, network access to the GMANE-style URLs referenced in the file, and a fixed email text format that began in October 2011.

## Integration Points
This script is not part of the normal build; it supports release and regression-history analysis for Valgrind developers. Its output can be post-processed when `--dump` is used.

## Risks
- The archive URL scheme is historical and may be unavailable.
- Parsing is tightly coupled to exact mail wording such as `Started at`, `Running regression tests`, and `==` failure delimiters.
- Distro recognition has a small hardcoded set and emits `UNKNOWN` for newer distributions.
- `split(/:/, $line)` assumes environment lines contain only one significant colon separator.

## Test/Build Signals
Useful signals are successful fetches for a known historical interval, nonzero parsed build counts, and plausible per-date totals. Parser changes should be checked with kept sample emails and both `--readable` and `--dump` outputs.
