# Research: sources/yasm/tools/python-yasm/pyxelator/lexer.py

## Purpose
Simple Python 2 lexer for preprocessed C declarations consumed by Pyxelator.

## Important APIs/Data Structures
Defines `Lexer`, `LexError`, token state helpers, typedef registration, `get_token`, and `get_brace_token`.

## Control Flow
Python control flow is organized around classes `LexError`, `Lexer` and top-level functions none visible in this file. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
