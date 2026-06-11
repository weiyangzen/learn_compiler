# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/limits.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/limits.h`
- **Purpose / symbols:** Wrapper that simply includes libc `<limits.h>`.
- **Integration / risks / notes:** Exists because freestanding generation rewrites includes to kernel paths. Very low complexity; low risk.
