# Research: sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/unaligned.h

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/unaligned.h`
- **Purpose / symbols:** User-space implementation of kernel unaligned-access helpers, including endianness detection, swap helpers, `get_unaligned_*`, `put_unaligned_*`, and generic `get_unaligned`/`put_unaligned` macros.
- **Dependencies / role / risks / notes:** Critical test shim because kernel-port `mem.h` relies on these semantics for all low-level loads/stores. There are correctness risks: `_swap16()` masks look suspicious (`0xF`/`0xF0` instead of full-byte masks), `get_unaligned_be16`/`put_unaligned_be16` are referenced in macros but not defined in the visible file, and some swap calls ignore returned values. This header deserves close scrutiny if kernel-port tests misbehave.
