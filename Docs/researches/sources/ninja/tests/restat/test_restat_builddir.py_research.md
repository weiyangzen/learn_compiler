# Research: sources/ninja/tests/restat/test_restat_builddir.py

## Purpose
This Python integration test verifies that `ninja -t restat --builddir=<dir>` updates the `.ninja_log` located under the specified build directory.

## Important APIs/data structures
The test class is `RestatBuildDirTest`. It uses temporary directories, `subprocess.run`, direct filesystem checks, `.ninja_log` line parsing, and nanosecond conversion from `os.path.getmtime`.

## Control flow
The test writes a build plan with `builddir = build`, runs Ninja to create `output.txt` and `build/.ninja_log`, extracts the original mtime field for `output.txt`, updates the output file mtime with `os.utime`, runs `ninja -t restat --builddir=build`, rereads the log, and asserts that the logged mtime increased.

## Dependencies
Dependencies are Python `os`, `subprocess`, `tempfile`, `time`, `unittest`, and `shutil` in teardown. It requires a built `./ninja`, shell `touch`, and a filesystem with mtime resolution sufficient for the explicit future timestamp.

## Integration points
This exercises Ninja's build log path selection, `builddir` handling, restat tool mode, disk stat code, and log rewrite behavior.

## Risks
The test parses `.ninja_log` by searching for `output.txt` and splitting on tabs, so format changes will require updates. It assumes mtimes are recorded in nanoseconds and that setting a future mtime is permitted. The short sleep is defensive but the explicit `+2` seconds is the real separation.

## Test/build signals
Passing this file signals that `restat` honors `--builddir` and rewrites the correct log entry after output mtimes change.
