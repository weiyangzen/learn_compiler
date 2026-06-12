# Research: sources/yasm/tools/python-yasm/pyxelator/ir.py

## Purpose
Intermediate-representation layer that converts cparse trees, normalizes declarations, tracks typedefs/tags/symbols, marks dependencies, and delegates Pyrex output.

## Important APIs/Data Structures
Defines IR node classes with helpers such as `ctype`, `cbasetype`, `deref`, `is_callback`, `TransUnit.transform`, `mark`, and `visit_declarator`.

## Control Flow
Python control flow is organized around classes `Node`, `Named`, `BasicType`, `Qualifier`, `StorageClass`, `Ellipses`, `GCCBuiltin`, `Identifier`, `TypeAlias`, `Function`, `Pointer`, `Array`, `Tag`, `Taged` and top-level functions none visible in this file. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
