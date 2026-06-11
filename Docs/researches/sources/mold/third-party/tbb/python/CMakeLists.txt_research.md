# Research: sources/mold/third-party/tbb/python/CMakeLists.txt

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/CMakeLists.txt`
- Purpose: drives build/install/test flow for the Python bindings package.
- Important symbols/configuration: `find_package(PythonInterp 3.5 REQUIRED)`, `python_copy`, `python_build`, `python_test`, `PYTHON_BUILD_WORK_DIR`, `TBB4PY_INCLUDE_STRING`.
- Dependencies/integration role: copies Python sources into a work dir, invokes `setup.py`, points extension build at `TBB::tbb`, installs the produced tree, and on non-Apple Unix adds the `rml` IPC helper library.
- Risks/study notes: relies on legacy `PythonInterp` and `distutils` workflows; the include-dir filtering around `BUILD_INTERFACE`/`TBB_FOUND` is subtle and easy to break during packaging changes.
