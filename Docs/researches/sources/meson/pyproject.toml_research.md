# Research: sources/meson/pyproject.toml

## Purpose
This file declares Meson's PEP 517 build-system backend and minimum build dependency for Python packaging frontends.

## Important APIs/Data Structures
The only section is `[build-system]`. `requires = ["setuptools>=42"]` declares the build requirement, and `build-backend = "setuptools.build_meta"` selects setuptools' PEP 517 backend.

## Control Flow
There is no executable control flow. Packaging tools such as pip, build, or gpep517 read this file before building/installing Meson from source and create an isolated build environment with the declared backend.

## Dependencies
The declared dependency is `setuptools>=42`. The backend is `setuptools.build_meta`, so packaging behavior also depends on setup metadata elsewhere in the Meson source tree.

## Integration Points
`run_meson_command_tests.py` can install Meson through `gpep517` or `pip`, both of which consult this file. Release scripts that build wheels or source distributions also depend on the backend declaration.

## Risks
A too-low or incompatible setuptools requirement can break modern build frontends. Changing the backend would affect installation tests, wheel/sdist generation, and downstream distro packaging assumptions. The file is minimal, so metadata errors will usually originate in setup configuration rather than here.

## Test/Build Signals
Signals include `python -m pip install .`, `python -m build`, `gpep517 install-from-source`, wheel creation, sdist creation, and command tests that verify installed Meson entry points.
