# Research: sources/mold/third-party/tbb/python/setup.py

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/python/setup.py`
- Purpose: legacy Python build script for the SWIG-based `tbb._api` extension and packaging metadata.
- Important symbols/configuration: environment-driven compiler selection (`CC`, `CXX`, `LDSHARED`), `TBBROOT`, `use_compiler_tbb`, extension `_tbb`, Linux `irml` linkage, hard-coded library search dirs.
- Dependencies/integration role: invoked by CMake custom targets; builds against headers/libs from either the environment or compiler-integrated TBB, and packages `tbb` plus `TBB.py`.
- Risks/study notes: uses `distutils`, broad `except:` blocks, and hard-coded platform paths like `lib/intel64/gcc4.8`; this is fragile for modern Python packaging and nonstandard install layouts.
