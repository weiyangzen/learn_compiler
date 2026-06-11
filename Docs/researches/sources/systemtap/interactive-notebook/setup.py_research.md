# Research: sources/systemtap/interactive-notebook/setup.py

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/setup.py`
Purpose: minimal Python packaging script for `isystemtap`. Important metadata is package name/version/URL and `packages=['isystemtap']`; dependency is `distutils.core`. Integration role: `stap-jupyter-install` copies this into a user-local directory and installs the kernel package from there. Study note: this is intentionally minimal and omits dependency specification.
