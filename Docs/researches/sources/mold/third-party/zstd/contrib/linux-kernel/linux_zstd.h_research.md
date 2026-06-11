# Research: sources/mold/third-party/zstd/contrib/linux-kernel/linux_zstd.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/linux_zstd.h`
- **Purpose / symbols:** Kernel-facing wrapper API for zstd because upstream symbols are not directly exported in-kernel. It typedefs many upstream types (`zstd_cctx`, `zstd_dctx`, `zstd_parameters`, `zstd_sequence`, etc.) and declares wrapper functions for single-pass, streaming, parameter selection, frame inspection, and external sequence producer registration.
- **Dependencies / role / risks / notes:** Depends on generated `<linux/zstd_lib.h>` and `<linux/zstd_errors.h>`. It is the stable-ish kernel integration contract layered over upstream zstd internals/public API. Risk is API drift: wrapper declarations must remain synchronized with the generated module implementations and upstream type semantics.
