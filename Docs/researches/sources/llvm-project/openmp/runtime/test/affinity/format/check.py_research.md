# Research: sources/llvm-project/openmp/runtime/test/affinity/format/check.py

## Purpose
This Python utility validates affinity-format test output using lightweight `CHECK` comments embedded in source files.

## Important APIs/data structures
The main structure is class `Checks`, which stores expected regex strings, captured output lines, a `check_no_output` flag, filename, and prefix. It defines `readStdin`, `readChecks`, `check`, and nested exception `CheckError`. The command-line interface uses `argparse` with `-c/--check-prefix`.

## Control flow
The script reads all standard input lines, scans the source file for either `<prefix>: NO_OUTPUT` or `<prefix>: num_threads=N <regex>` comments, expands each `num_threads` directive into N expected regex matches, then consumes matching output lines in any order by deleting each matched line. It errors if an expected regex is missing or if extra output remains.

## Dependencies
It depends only on Python standard modules `os`, `sys`, `argparse`, and `re`. It is invoked from lit RUN lines with `%python %S/check.py -c <prefix> %s`.

## Integration points
Most files in `runtime/test/affinity/format` use this script instead of FileCheck because affinity output order can vary across threads and each expected pattern may repeat by thread count.

## Risks
The checker treats expected regexes as unordered and deletes the first matching output line, so it does not validate sequence. Regexes embedded in C comments must escape special characters correctly. If checks are absent, the script prints "Nothing to check for" and succeeds, which can hide malformed test comments.

## Test/build signals
Success is a zero script exit after consuming all output. Failures report missing expected patterns, unexpected output, or output present when `NO_OUTPUT` was requested.
