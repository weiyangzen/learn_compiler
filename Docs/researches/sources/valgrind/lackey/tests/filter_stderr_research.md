# Research: sources/valgrind/lackey/tests/filter_stderr

## Purpose
This shell filter normalizes Lackey stderr output so regression tests can compare stable text instead of version banners, copyright lines, and variable numeric values.

## Important APIs/Data Structures
The script is a pipeline. It computes `dir=\`dirname $0\``, invokes `../../tests/filter_stderr_basic`, removes the Lackey banner and following copyright line with `sed`, invokes `../../tests/filter_numbers`, and finally normalizes singular wording by replacing ` call ` with ` calls `.

## Control Flow
Input flows through each pipeline stage in order. The first shared filter handles generic Valgrind stderr normalization, the first `sed` removes Lackey-specific heading text, the number filter replaces unstable numbers, and the final `sed` stabilizes singular/plural call-count output.

## Dependencies
It depends on `/bin/sh`, `dirname`, `sed`, `../../tests/filter_stderr_basic`, and `../../tests/filter_numbers`. It assumes it is executed from a location where the relative paths to shared filters are valid.

## Integration Points
The Lackey test harness uses this script through `lackey/tests/Makefile.am` and `.vgtest` metadata to normalize actual stderr before comparing against `true.stderr.exp`.

## Risks
The banner-removal range `"/^Lackey, an example Valgrind tool/ , /./ d"` is tightly coupled to current output formatting. If the banner changes, expected output may include unstable lines. The relative path to `filter_numbers` is not prefixed by `$dir`, so invocation directory matters.

## Test/Build Signals
The relevant signal is running Lackey's tests and confirming filtered stderr matches the expected file. Packaging should include this script through `dist_noinst_SCRIPTS`.
