# Research: sources/lttng-ust/src/python-lttngust/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/Makefile.am`
Purpose: Automake wrapper for building/installing Python bindings through `setup.py`. Important configuration: `STATIC_BINDINGS_DEPS`, generated deps (`version.py`, `setup.py`), Python-version-specific `PY_INSTALL_OPTS`, recorded install manifest `installed_files.txt`; deps: Autotools variables and Python. Integration role: copies source files into builddir, runs `setup.py build/install`, and synthesizes an uninstall target by replaying recorded installed paths; risk/study note: uninstall relies on `xargs rm -rf` over a generated file list, so correctness of `installed_files.txt` is critical.
