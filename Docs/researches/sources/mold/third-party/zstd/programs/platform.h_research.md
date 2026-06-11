# Research: sources/mold/third-party/zstd/programs/platform.h

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/platform.h`
Purpose: central platform/compiler feature-detection header. Key configuration: Visual Studio warning/workaround macros, `__64BIT__`, large-file feature macros, `PLATFORM_POSIX_VERSION`, console detection `IS_CONSOLE()`, binary/sparse file macros, defaults such as `ZSTD_SPARSE_DEFAULT`, `ZSTD_SETPRIORITY_SUPPORT`, `ZSTD_NANOSLEEP_SUPPORT`. Dependencies: heavily conditional system headers (`unistd.h`, `io.h`, `windows.h`, `winioctl.h`, `stdio.h`). Integration: included early by `util.h`, `timefn.c`, CLI code to normalize OS behavior and feature-test macros. Risks/study notes: include order matters because it sets feature macros before system headers; many platform branches increase maintenance risk.
