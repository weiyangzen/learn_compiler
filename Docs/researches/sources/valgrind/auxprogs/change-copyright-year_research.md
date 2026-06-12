# Research: sources/valgrind/auxprogs/change-copyright-year

## Purpose

`change-copyright-year` is a maintenance script for bulk-updating Valgrind copyright-year ranges in source-like files.

## Important APIs and Data Structures

- A `find` command enumerates matching files while trying to skip `.git`.
- For each file, the script skips symbolic links and runs two Perl substitutions: one for `Copyright (C)` ranges and one for `Copyright IBM Corp.` ranges.
- Temporary output uses `tmp.$$` before replacing the original file.

## Control Flow

The script loops over discovered paths, echoes each path, skips symlinks, rewrites through Perl into a temporary file, moves it back, and repeats for the IBM-specific pattern.

## Dependencies

It depends on `/bin/sh`, `find`, `perl`, `mv`, and execution from the base directory of a Valgrind workspace. The substitutions are hardcoded from `-2015` to `-2017`.

## Integration Points

This is a one-off repository maintenance helper. It affects C/header/assembly/autoconf input files and is intended to be checked by reviewing the resulting diff.

## Risks

The `find` expression mixes `-o` and `-type f` without parentheses, so matching behavior may be broader or narrower than intended. Filenames with spaces are not handled. The year patterns are stale and hardcoded. It rewrites files in place, so accidental execution can create broad changes.

## Test and Build Signals

Signals are the printed file list and a reviewed diff containing only intended copyright year changes. A subsequent build can catch accidental edits to generated or syntax-sensitive files.
