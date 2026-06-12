# Research: sources/ninja/src/gen_doxygen_mainpage.sh

## Purpose

Generates a Doxygen mainpage wrapper that embeds one or more input files as verbatim sections.

## Important APIs/Data Structures

Defines shell helpers `stderr`, `error`, `generate_header`, `generate_footer`, and `include_file`; uses a global `STATUS` to remember readable-file failures.

## Control Flow

The script validates that at least one input is provided, prints a Doxygen mainpage header, iterates all arguments, emits a section and verbatim block for readable files, then prints the footer and exits with accumulated status.

## Dependencies

Depends on POSIX shell builtins, `basename`, `cat`, and Doxygen comment syntax.

## Integration Points

Used by documentation generation to aggregate project text into a generated main page.

## Risks

It uses `local`, which is common in many `/bin/sh` implementations but not strictly POSIX everywhere. Input file names become section identifiers directly.

## Test/Build Signals

Build signal is successful execution in doc-generation jobs; unreadable inputs produce stderr errors and a nonzero exit status.
