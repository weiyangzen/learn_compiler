# Research: sources/meson/mesonbuild/modules/qt4.py

## Purpose
This module is the Qt 4-specific entry point for Meson's Qt helper functionality. It delegates all behavior to the shared `_qt.QtBaseModule` with `qt_version=4`.

## Important APIs/Data Structures
`Qt4Module` extends `QtBaseModule` and sets `INFO = ModuleInfo('qt4')`. No methods are implemented locally; they are inherited from the base Qt module.

## Control Flow
Construction calls `QtBaseModule.__init__(interpreter, qt_version=4)`. `initialize()` returns a `Qt4Module` instance.

## Dependencies
The file depends on `. _qt.QtBaseModule` and `ModuleInfo`. Type-only imports reference Meson's `Interpreter`.

## Integration Points
Meson users importing `qt4` receive the shared Qt module API configured for Qt 4 tool names, dependencies, and conventions as implemented in `_qt.py`.

## Risks
All functional risk is in the base Qt module. This wrapper can only misconfigure the version number or metadata. Because Qt 4 is old, external tool availability is likely the main practical issue.

## Test/Build Signals
Signals are successful module import and inherited Qt helper behavior using Qt 4. Tests should verify that the module initializes with version 4 and that base-module tool detection targets Qt 4 binaries.
