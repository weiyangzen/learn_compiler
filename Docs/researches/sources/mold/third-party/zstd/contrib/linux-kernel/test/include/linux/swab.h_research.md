# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/swab.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/swab.h`
- **Purpose / symbols:** Shim implementing `swab32` and `swab64` via compiler builtins.
- **Integration / risks / notes:** Supports endian helpers in the kernel-specific `mem.h`. Narrow and straightforward.
