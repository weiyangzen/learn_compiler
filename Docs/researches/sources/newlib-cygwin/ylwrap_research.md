# Research: sources/newlib-cygwin/ylwrap

## Purpose

`ylwrap` is Automake's wrapper for `lex` and `yacc` style tools. It runs a generator in a temporary directory, renames generated files to desired output names, adjusts `#line` directives and include/header guards, and avoids rewriting unchanged generated files.

## Important APIs and Data Structures

- Shell helpers `get_dirname()`, `guard()`, and `quote_for_sed()` derive path prefixes, include guard names, and safe sed patterns.
- `sed_fix_filenames` and `sed_fix_header_guards` accumulate rename substitutions from output/desired pairs.
- `dirname=ylwrap$$` is the temporary working directory.
- Trap handlers clean the temporary directory on common signals.

## Control Flow

The script handles `--help`, `--version`, and optional `--basedir`, converts relative input and generator paths to absolute paths, collects generated-file rename pairs until `--`, creates a temporary directory, runs the generator there, then iterates generated outputs. Existing non-parser outputs are compared before replacement to avoid unnecessary rebuilds. Missing parser output is treated as an error; missing optional files are tolerated.

## Dependencies

It depends on POSIX shell, `sed`, `cmp`, `mv`, `rm`, and the invoked lexer/parser generator. It is maintained upstream by Automake.

## Integration Points

Autotools-generated make rules use this wrapper when parser generators emit fixed names such as `y.tab.c` but the build wants project-specific file names.

## Risks

The script uses process-ID-based temporary directories and shell quoting conventions, so unusual paths can stress portability. Rename logic depends on generated filenames matching expected output names. Missing non-parser files are intentionally tolerated, which can hide generator option mistakes.

## Test and Build Signals

Build signals include successful parser generation, renamed outputs with adjusted includes/guards, unchanged headers not touching timestamps, and temporary directories being removed on success or interrupted runs.
