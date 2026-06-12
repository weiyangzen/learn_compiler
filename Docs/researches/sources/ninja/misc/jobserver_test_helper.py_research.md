# Research: sources/ninja/misc/jobserver_test_helper.py

## Purpose

`jobserver_test_helper.py` is a small command used by `jobserver_test.py` build rules. It sleeps for a configurable duration and writes start and end timestamps to an output file so tests can infer command overlap.

## Important APIs/Data Structures

- `main()` parses `--duration-ms` and a required `output_file` path.
- `Path.write_text()` writes two lines: the timestamp before sleeping and the timestamp after sleeping.
- `time.time_ns()` supplies nanosecond-resolution timestamps for overlap calculations.

## Control Flow

The script parses arguments, records the current time, sleeps for `duration_ms / 1000.0`, writes the start and finish timestamps separated by newlines, and returns zero. The module exits through `sys.exit(main())` when run as a script.

## Dependencies

It depends only on Python standard library modules: `argparse`, `time`, `sys`, and `pathlib.Path`. Its behavior is consumed by `jobserver_test.py`, which assumes exactly two newline-terminated integer lines in each output file.

## Integration Points

Ninja build rules in generated manifests invoke this script through the current Python interpreter with `-S`. The generated output files become test measurements for the jobserver scheduler, so the file format is part of the local test contract.

## Risks

The script uses wall-clock time rather than a monotonic clock, so system time adjustments could distort spans. Very short durations may be affected by scheduler jitter. A failed write or missing output directory propagates as a nonzero command failure to Ninja.

## Test/Build Signals

The direct smoke signal is `python3 sources/ninja/misc/jobserver_test_helper.py --duration-ms=1 /tmp/out` producing two integer lines. In normal use, `jobserver_test.py` validates the format and timing indirectly.
