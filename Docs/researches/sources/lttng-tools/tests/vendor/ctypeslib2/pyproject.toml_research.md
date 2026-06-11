# Research: sources/lttng-tools/tests/vendor/ctypeslib2/pyproject.toml

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/pyproject.toml`
Purpose: primary packaging/build metadata for the vendored `ctypeslib2` Python project. It declares a setuptools backend, `clang>=11` runtime dependency, `clang2py` console entrypoint, explicit package list, and packaged template data files.

Important configuration: dynamic versioning via `setuptools_scm`, Black line length 120, Pylint max line length 120, and coverage `relative_files = true`. Integration role: this is the canonical modern build config; `setup.py` is just a compatibility shim.
