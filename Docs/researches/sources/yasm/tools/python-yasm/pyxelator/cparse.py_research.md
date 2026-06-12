# Research: sources/yasm/tools/python-yasm/pyxelator/cparse.py

## Purpose
Python 2 C declaration parser that builds an initial tree for typedefs, functions, pointers, arrays, structs, unions, enums, and declarations.

## Important APIs/Data Structures
Defines parser node classes such as `Declaration`, `Declarator`, `DeclarationSpecifiers`, `Struct`, `Union`, `Enum`, `ParameterDeclaration`, and `TransUnit`.

## Control Flow
Python control flow is organized around classes `Node`, `BasicType`, `Qualifier`, `StorageClass`, `Typedef`, `Ellipses`, `GCCBuiltin`, `Identifier`, `Function`, `Pointer`, `Array`, `Tag`, `Compound`, `Struct` and top-level functions `run0`, `run1`. The scripts generally transform input text or preprocessed headers into generated binding artifacts.

## Dependencies
Depends on Python 2-era syntax and standard modules plus sibling pyxelator modules where imported. Some paths also depend on external tools such as the C preprocessor or `nm`.

## Integration Points
Integrated through `tools/python-yasm/Makefile.inc`, which invokes these scripts while generating optional Python binding files.

## Risks
Python 2 syntax, shell-command construction, partial C parsing, mutable tree transforms, and generated-file determinism are the major maintenance risks.

## Test/Build Signals
Signals are successful script execution, generated `.pxi` or expected hex output, and downstream Cython/build success.
