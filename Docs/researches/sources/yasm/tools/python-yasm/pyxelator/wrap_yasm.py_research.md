# Research: sources/yasm/tools/python-yasm/pyxelator/wrap_yasm.py

## Purpose
Entry point for generating Cython/Pyrex declarations for the Yasm C API.

## Important APIs/Data Structures
Defines `mk_tao()` and `main()`, configures preprocessor flags, selects Yasm headers, builds a `WorkUnit`, and writes `_yasm.pxi`-style output.

## Control Flow
Python control flow is organized around classes none visible in this file and top-level functions `mk_tao`, `main`. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
