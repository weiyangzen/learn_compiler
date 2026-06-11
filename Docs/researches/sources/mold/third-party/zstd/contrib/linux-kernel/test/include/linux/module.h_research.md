# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/module.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/module.h`
- **Purpose / symbols:** Shim for module/export macros: `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, `MODULE_LICENSE`, and `MODULE_DESCRIPTION`.
- **Integration / risks / notes:** Allows module-style source files to compile in user space by turning exports into dummy pointers. Good enough for linkage smoke tests, not for real module semantics.
