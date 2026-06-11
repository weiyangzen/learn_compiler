# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/errno.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/errno.h`
- **Purpose / symbols:** Minimal errno shim defining `EINVAL 22`.
- **Integration / risks / notes:** Only enough for xxHash/test code paths shown here. Risk is obvious incompleteness if more errno values are needed.
