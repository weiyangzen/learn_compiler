# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/compiler.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/compiler.h`
- **Purpose / symbols:** Minimal shim for kernel compiler annotations in tests: defines `inline`, `noinline`, and `fallthrough`.
- **Integration / risks / notes:** Lets generated freestanding code compile outside the kernel. Very small surface; risk is under-modeling actual kernel compiler macro behavior.
