# Research: sources/perfetto/gn/standalone/toolchain/linux_find_llvm.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/linux_find_llvm.py`
- Searches `PATH` for `clang` then versioned `clang-*`, filters out non-compiler tools, runs `-print-resource-dir`, and prints three lines: LLVM resource dir, chosen `clang`, and matching `clang++`.
- This is used by `llvm.gni` to locate a non-hermetic system clang on Linux. Risks: first viable candidate wins, output protocol is positional, and discovery is only as robust as naming conventions on `PATH`.
