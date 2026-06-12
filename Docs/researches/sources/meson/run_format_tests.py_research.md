# Research: sources/meson/run_format_tests.py

## Purpose
This script enforces lightweight repository formatting rules: no tab indentation in selected source/documentation files, no DOS line endings, and no symlinks in test data except one allowed Boost fixture path.

## Important APIs/Data Structures
`check_file(file: Path)` scans a file's bytes line by line. `check_format()` defines checked suffixes and skipped directory substrings, walks the repository, and invokes `check_file()`. `check_symlinks()` checks `test cases/**/*` for symlinks.

## Control Flow
When run as a script, it changes to its own directory if needed, then runs `check_format()` and `check_symlinks()`. `check_format()` walks from `.`, skips roots containing any skip string, checks files with relevant suffixes except `sitemap.txt` and `meson-test-run.txt`, and raises `SystemExit` on the first violation. `check_file()` flags regex-matched tab indentation and lines ending in carriage return.

## Dependencies
Dependencies include `os`, `re`, and `pathlib.Path`. It has no Meson-internal imports.

## Integration Points
This is a repository hygiene test usually invoked by CI or developer test scripts. It protects test data compatibility with packaging workflows that do not preserve symlinks and keeps source/doc line endings consistent.

## Risks
Directory skipping uses substring checks against root paths, so unrelated paths containing a skip token can be skipped unintentionally. Tab detection only catches spaces followed by tabs, matching indentation policy rather than all tab characters. The symlink exception is path-string based and may need updating if fixtures move.

## Test/Build Signals
The signal is zero exit status from the script. Failure messages identify the file and line for formatting issues or the symlink path for test-data violations.
