# Research: sources/meson/test cases/common/208 link custom/custom_stlib.py

## Purpose
This Python/script helper supports the `208 link custom` Meson regression case for link custom. It is used as a generator, checker, wrapper, fake tool, or custom-command helper for the adjacent build definitions.

## Important APIs/Data Structures
Important script APIs/data structures are imports `argparse`, `pathlib`, `platform`, `shutil`, `subprocess`, `sys`, functions `generate_lib`, `generate_lib_gnulike`, `generate_lib_msvc`, `get_pic_args`, classes none visible, and command-line entry handling `present`.

## Control Flow
Meson or the test harness invokes this script from a custom target, generator, run target, test, or fake external-project step. Control flows through top-level argument parsing or helper functions, performs file generation/copying/comparison/tool emulation, and exits with status to signal success or failure.

## Dependencies
Dependencies are Python, command-line arguments supplied by Meson substitutions such as `@INPUT@`/`@OUTPUT@`, and any local files it reads or writes. Neighbor files in scope include `custom_target.c`, `custom_target.py`, `dummy.c`, `lib.c`, `meson.build`, `outerlib.c`, `prog.c`.

## Integration Points
The script is an integration point for Meson custom target semantics, generator semantics, quoting behavior, dependency tracking, external project wrapping, or test validation.

## Risks
Argument ordering, path handling, newline handling, executable bits, and exit codes are part of the test contract. Rewriting the helper too generally can hide the edge case that the test is meant to expose.

## Test/Build Signals
Signals are the expected generated output files, no unexpected stderr/stdout unless the case checks it, and a zero or deliberately nonzero exit code matching the Meson test expectation.
