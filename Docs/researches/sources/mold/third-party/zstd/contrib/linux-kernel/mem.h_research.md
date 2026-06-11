# Research: sources/mold/third-party/zstd/contrib/linux-kernel/mem.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/mem.h`
- **Purpose / symbols:** Linux-kernel-specific replacement for zstd’s `mem.h`, mapping byte-order and unaligned-access helpers to kernel facilities. Defines zstd integer aliases, `MEM_read*`/`MEM_write*`, LE/BE helpers, and swap functions using `get_unaligned*`, `put_unaligned*`, and `swab*`.
- **Dependencies / role / risks / notes:** Depends on kernel-style headers `unaligned.h`, `compiler.h`, `swab.h`, `types.h`, and `debug.h`. It is a key portability layer for the freestanding port. Risk is platform assumption mismatch; correctness relies on the test shim headers accurately modeling kernel behavior.
