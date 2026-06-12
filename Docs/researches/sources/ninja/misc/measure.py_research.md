# Research: sources/ninja/misc/measure.py

## Purpose

`measure.py` is a lightweight benchmark helper that repeatedly runs a command with output suppressed and reports individual samples plus a best-time estimate.

## Important APIs/Data Structures

- `run(cmd, repeat=10)` runs the command ten times by default.
- `subprocess.call()` executes the command while redirecting stdout and stderr to `/dev/null`.
- `samples` stores elapsed milliseconds for each repetition.

## Control Flow

The script validates that at least one command argument was provided, then calls `run()` with `sys.argv[1:]`. `run()` prints a sampling prefix, records wall-clock time before and after each command execution, appends the elapsed time, prints each integer millisecond sample, and finally prints the minimum sample plus the average distance from that minimum.

## Dependencies

The file depends on Python `time`, `subprocess`, `sys`, and typing annotations. It assumes `/dev/null`, so it is Unix-oriented.

## Integration Points

This utility can wrap Ninja performance commands, parser tests, or generated manifest builds without modifying the measured command. It is standalone and does not import Ninja modules.

## Risks

It ignores subprocess exit codes, so failed commands can appear as fast benchmark samples. It uses `time.time()` rather than a monotonic timer. Suppressing all output can hide warnings or setup failures. The best-of-ten estimate is intentionally optimistic and should not be treated as a statistically rigorous benchmark.

## Test/Build Signals

Run `python3 sources/ninja/misc/measure.py true` or another fast command and expect ten `ms` samples followed by an `estimate:` line. For real performance work, confirm separately that the measured command succeeds.
