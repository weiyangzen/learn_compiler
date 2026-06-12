# Research: sources/yasm/m4/pythonhead.m4

## Purpose
Checks whether Python extension headers are usable.

## Important APIs/Data Structures
Defines `AM_CHECK_PYTHON_HEADERS` and substitutes `PYTHON_INCLUDES`.

## Control Flow
Requires Python, finds `python-config`, derives include flags or uses `PYTHON_INCLUDES`, temporarily appends them to `CPPFLAGS`, and preprocesses `Python.h`.

## Dependencies
Autoconf, Automake Python macro, Python interpreter/config script, and C preprocessor.

## Integration Points
Integrates optional Python extension/build components with configure.

## Risks
Risk is Python version mismatch between interpreter and headers or missing `python-config`.

## Test/Build Signals
Signal is configure reporting Python headers found/not found and substituting include flags.
