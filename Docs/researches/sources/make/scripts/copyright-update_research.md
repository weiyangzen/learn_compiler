# Research: sources/make/scripts/copyright-update

## Purpose
Maintainer helper that runs gnulib's `update-copyright` across the GNU Make tracked source set while excluding files that require special treatment.

## Important APIs/data structures
Defines `EXCLUDE`, `update`, `die`, `getfiles`, and `run`.  Supports `-v` to list targeted files and `-f` to force execution in less-clean states.

## Control flow
It locates the updater from `UPDATE_COPYRIGHT` or `GNULIB_SRCDIR`, parses one option, verifies root/clean-workspace assumptions unless forced, exports `UPDATE_COPYRIGHT_USE_INTERVALS=1`, runs the updater on `git ls-files` minus exclusions, and prints manual follow-up reminders.

## Dependencies
Requires `/bin/sh`, git, grep/sort for listing, a gnulib `update-copyright` executable, and a GNU Make workspace root containing `src/makeint.h`.

## Integration points
Used during release/maintenance cycles to update copyright notices consistently without touching generated or excluded files.

## Risks
It rewrites many tracked files.  Exclusion rules must stay current for files with special licenses or manual copyright strings, and `-f` bypasses workspace cleanliness protection.

## Test/build signals
`-v` should list the intended file set.  A normal run should fail in generated/dirty conditions and, when successful, leave only expected copyright diffs plus manual reminders for `doc/make.texi` and `src/main.c`.
