# Research: sources/perfetto/gn/standalone/toolchain/llvm-strip.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/toolchain/llvm-strip.py`
- Tiny `exec()` wrapper that runs `llvm-objcopy` with `argv0` forced to `llvm-strip`, relying on LLVM frontend mode switching by executable name.
- Integration is in Linux strip command generation where hermetic `llvm-objcopy` must behave like `strip`. Risk is low but behavior depends on LLVM’s argv0-sensitive frontend contract.
