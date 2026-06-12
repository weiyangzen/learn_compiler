# Research: sources/yasm/m4/cython.m4

## Purpose
Checks whether an adequate Cython installation is available.

## Important APIs/Data Structures
Defines `CYTHON_CHECK_VERSION`, `CYTHON_VERSION`, and `CYTHON_FOUND`.

## Control Flow
Requires Python, runs a Python command importing `Cython.Compiler.Version`, optionally compares against a minimum version, and executes success/failure actions.

## Dependencies
Autoconf, Automake Python macro, Python interpreter, and Cython package.

## Integration Points
Integrates optional generated-source workflows that need Cython.

## Risks
Risk is depending on Python import behavior and version string format.

## Test/Build Signals
Signal is configure reporting `CYTHON_FOUND=yes` or the configured failure action.
