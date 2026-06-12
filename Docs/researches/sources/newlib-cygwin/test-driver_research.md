# Research: sources/newlib-cygwin/test-driver

## Purpose
This Automake test driver runs one test command, captures its log, classifies the result, and writes `.trs` metadata for parallel test harnesses.

## Important APIs/Data Structures
Mandatory options are `--test-name`, `--log-file`, and `--trs-file`. Optional controls include `--expect-failure`, `--color-tests`, and `--enable-hard-errors`. Internal variables include `estatus`, `tweaked_estatus`, result fields `res`, `recheck`, and `gcopy`, plus ANSI color variables.

## Control Flow
The script parses options under `set -u`, validates mandatory arguments, sets colors, installs traps that remove partial log/TRS files on signals, executes the test command with stdout/stderr redirected to the log file, maps the exit status and expected-failure setting to PASS/FAIL/SKIP/ERROR/XPASS/XFAIL, appends a summary line to the log, prints the result to console, and writes TRS metadata.

## Dependencies
It depends on `/bin/sh` and standard shell redirection. It is maintained by Automake and follows Automake's convention that exit 77 means SKIP and exit 99 means hard ERROR unless hard errors are disabled.

## Integration Points
Automake-generated `make check` rules invoke this script for individual tests. The `.log` and `.trs` files are later consumed by the aggregate test report machinery.

## Risks
The script intentionally deletes log/TRS files on interrupted runs, which can remove partial diagnostics. It also assumes option arguments follow separate options, not `--name=value` forms beyond what the generated caller supplies.

## Test/Build Signals
PASS, FAIL, SKIP, ERROR, XPASS, or XFAIL is printed as `RESULT: test-name`. The TRS file records `:test-result:`, `:global-test-result:`, `:recheck:`, and `:copy-in-global-log:`.
