# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/types.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/types.h`
- **Purpose / symbols:** Minimal type shim including `<stddef.h>` and `<stdint.h>`.
- **Integration / risks / notes:** Supplies kernel-like integer types used by generated code and test shims. Incomplete relative to real kernel `types.h`, but enough for this harness.
