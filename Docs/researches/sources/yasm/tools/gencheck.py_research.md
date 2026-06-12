# Research: sources/yasm/tools/gencheck.py

## Purpose
Maintainer utility that generates expected hex output from specially annotated assembly comments.

## Important APIs/Data Structures
Defines `gen_expected(fout, fin)` and parses comment byte tokens after semicolons.

## Control Flow
Python control flow is organized around classes none visible in this file and top-level functions `gen_expected`. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
