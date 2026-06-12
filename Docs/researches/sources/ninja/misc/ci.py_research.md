# Research: sources/ninja/misc/ci.py

## Purpose

`misc/ci.py` is a lightweight repository hygiene checker for Ninja CI. It scans files and reports missing final newlines, Windows line endings, and trailing whitespace.

## Important APIs and Data Structures

- `ignores` lists path prefixes excluded from scanning.
- `error_count` accumulates failures.
- `error(path, msg)` prints colored diagnostics and increments the count.
- Optional GitPython integration uses `repo.ignored(path)` to skip ignored files.

## Control Flow

The script attempts to open the repository with GitPython, walks all files under `.`, skips configured and gitignored paths, reads each file as bytes, decodes lines, checks newline and whitespace rules, ignores binary or undecodable files, and exits with the number of errors.

## Dependencies

It depends on Python 3, `os.walk`, optional GitPython, and terminal ANSI color support for readable diagnostics.

## Integration Points

The Fedora GitHub Actions job runs this script before CMake configuration. It enforces source-tree hygiene independent of compiler behavior.

## Risks

Without GitPython, ignored files are scanned unless covered by `ignores`. Reading entire files into memory can be inefficient for large files. The newline check runs per line after `readlines()`, so binary decode failures skip all checks for that file.

## Test and Build Signals

Signals include exit code zero on a clean tree, clear path/line diagnostics on whitespace problems, and expected skipping of generated parser sources and ignored files.
