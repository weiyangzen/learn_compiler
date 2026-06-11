# Research: sources/mold/third-party/tbb/cmake/python/test_launcher.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/cmake/python/test_launcher.cmake`
Locates a built Python TBB module under `PYTHON_MODULE_BUILD_PATH`, then runs `python -m tbb test` with `LD_LIBRARY_PATH` pointed at built binaries. It still relies on deprecated `FindPythonInterp` behavior guarded by `CMP0148`. Risks are Linux-centric library-path handling, ambiguous module selection when multiple matches exist, and an error message that references undefined `${cmd}`.
