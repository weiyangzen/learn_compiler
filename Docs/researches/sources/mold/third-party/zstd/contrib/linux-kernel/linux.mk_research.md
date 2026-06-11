# Research: sources/mold/third-party/zstd/contrib/linux-kernel/linux.mk

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/linux.mk`
- **Purpose / configuration:** Kernel Kbuild fragment declaring object groups `zstd_compress`, `zstd_decompress`, and `zstd_common`, and mapping them to specific generated source files.
- **Integration / risks / notes:** This is the handoff point from the generated freestanding tree into Linux’s build system. ABI/tooling relevance is high because exported kernel modules depend on exactly this object partitioning. Risk is drift if generated source names or required source lists change upstream.
