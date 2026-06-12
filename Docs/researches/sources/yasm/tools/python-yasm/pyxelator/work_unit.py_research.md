# Research: sources/yasm/tools/python-yasm/pyxelator/work_unit.py

## Purpose
Driver abstraction for preprocessing C headers, parsing them, transforming IR, and writing Pyxelator output.

## Important APIs/Data Structures
Defines `WorkUnit` with `mkheader`, `parse`, `transform`, `output`, plus `callcmd` and `get_syms`.

## Control Flow
Python control flow is organized around classes `WorkUnit` and top-level functions `callcmd`, `file_exists`, `get_syms`. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
