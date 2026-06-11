# Research: sources/llvm-project/llvm/tools/llvm-shlib/gen-msvc-exports.py

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-shlib/gen-msvc-exports.py`
- Generates an exports file for the Windows `LLVM-C` DLL by running `llvm-nm -g` on a list of `.lib` files and extracting defined `LLVM*` symbols, with optional leading-underscore handling for 32-bit builds.
- Integration role is a CMake-invoked build step for MSVC. Risk/study note: output is line-based and non-deduplicated in this script, so duplicate export names from multiple libs are possible unless later tooling tolerates or coalesces them.
