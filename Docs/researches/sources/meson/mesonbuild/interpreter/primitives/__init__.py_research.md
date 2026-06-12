# Research: sources/meson/mesonbuild/interpreter/primitives/__init__.py

## Purpose
`primitives/__init__.py` defines the public import surface for Meson interpreter primitive holders. It re-exports holder classes for arrays, booleans, dictionaries, integers, ranges, and strings, plus special string subclasses used by version, dependency-variable, and option handling.

## Important APIs/Data Structures
- `__all__` lists every primitive symbol intended for package-level import.
- Re-exported holder classes include `ArrayHolder`, `BooleanHolder`, `DictHolder`, `IntegerHolder`, `RangeHolder`, and `StringHolder`.
- Re-exported string specializations include `MesonVersionString`, `DependencyVariableString`, and `OptionString` with their holders.

## Control Flow
There is no dynamic control flow. The module imports each primitive implementation so other code can use `from .primitives import ...` and receive a stable set of symbols.

## Dependencies
- Local primitive modules: `array`, `boolean`, `dict`, `integer`, `range`, and `string`.

## Integration Points
- `InterpreterBase` holder maps use these classes to wrap raw Python primitives into Meson interpreter objects.
- `mesonmain.py` imports `MesonVersionString` for `meson.version()`.
- Other interpreter modules can import primitive holders from this package instead of per-file modules.

## Risks
- Omitting a holder from `__all__` or the imports can break broad package imports.
- Adding new primitive holders requires updating this file to keep the package-level API complete.

## Test/Build Signals
- Import smoke tests for `mesonbuild.interpreter.primitives` catch broken exports.
- Interpreter startup indirectly validates that primitive holders can be imported and registered.
