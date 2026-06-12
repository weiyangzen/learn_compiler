# Research: sources/valgrind/none/tests/arm64/filter_nan

## Purpose
This shell filter normalizes a platform-dependent NaN spelling in ARM64 test output. It rewrites the text `special value 7 = nan` to `special value 7 = -nan` so expected-output comparisons tolerate one known sign-format difference.

## Important APIs/Data Structures
- The script has a POSIX shell shebang: `#! /bin/sh`.
- A single `sed` substitution is the only operation.
- The input and output streams are implicit stdin and stdout, making the script usable as a test-suite filter stage.

## Control Flow
The shell starts `sed`, which reads stdin line by line and applies one literal substitution wherever the exact text appears. No file arguments, conditionals, loops, or temporary files are used.

## Dependencies
- POSIX `/bin/sh`.
- `sed` available in the test environment.
- Upstream test output that may contain the exact NaN text being normalized.

## Integration Points
This file integrates with Valgrind test harness output filtering for ARM64 tests. It is executable and can be inserted between a test command and output comparison to stabilize NaN sign rendering.

## Risks
- The substitution is exact and will not normalize alternate capitalization, spacing, or additional context.
- It intentionally maps positive-looking `nan` text to `-nan`, so using it on unrelated output could mask a meaningful sign difference.
- The script depends on being invoked from an environment where stdin is the test output stream.

## Test/Build Signals
There is no compile step. The relevant signal is that executing the script with sample input containing `special value 7 = nan` emits `special value 7 = -nan`, while other lines pass through unchanged.
