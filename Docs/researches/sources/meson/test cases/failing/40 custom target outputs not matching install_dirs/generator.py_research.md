# Research: sources/meson/test cases/failing/40 custom target outputs not matching install_dirs/generator.py

## Purpose
Provides a Python helper for `40 custom target outputs not matching install_dirs`, normally used as a generator, copier, preprocessor, custom target command, or runtime test script in the Meson fixture.

## Important APIs/Data Structures
Python function(s): none visible. Imported module(s): `sys`. Command-line/file placeholder usage: yes.

## Control Flow
Meson invokes this script through `find_program()`, `custom_target()`, `generator()`, or `test()`. The script reads command-line arguments or fixture files, performs a narrow transformation/check, and exits with a status consumed by Meson.

## Dependencies
Depends on the Python interpreter selected by Meson and imported module(s) `sys`; file inputs are supplied by the adjacent build definition.

## Integration Points
Integrated as an executable helper for the `40 custom target outputs not matching install_dirs` test case, so command-line contract and output filenames must match the Meson rule that calls it.

## Risks
Risks include platform path handling, missing execute permissions, argument-order drift, and nonzero exits that are expected in negative tests but failures elsewhere.

## Test/Build Signals
Useful signals are successful script discovery, expected output file creation or comparison, and an exit status matching the surrounding Meson test metadata.
