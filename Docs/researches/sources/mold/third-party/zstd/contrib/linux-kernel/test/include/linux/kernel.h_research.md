# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/kernel.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/kernel.h`
- **Purpose / symbols:** Tiny kernel shim defining `WARN_ON` and alignment macros `PTR_ALIGN`, `ALIGN`, and `ALIGN_MASK`.
- **Integration / risks / notes:** Supports generated code expecting kernel helpers. Risk is semantic mismatch because `WARN_ON` is stubbed away and alignment macros assume compatible host types/extensions.
