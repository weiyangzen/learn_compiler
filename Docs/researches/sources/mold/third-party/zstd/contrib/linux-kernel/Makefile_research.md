# Research: sources/mold/third-party/zstd/contrib/linux-kernel/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/contrib/linux-kernel/Makefile`
- **Purpose / configuration:** Generates a freestanding Linux-kernel-compatible zstd tree using `freestanding.py`, then copies kernel wrapper sources/headers and test Makefile pieces. Important defines/undefines disable intrinsics, legacy support, Windows/compiler-specific paths, threading, tracing, and assembly; includes are rewritten toward Linux headers and xxHash becomes external.
- **Integration / risks / notes:** This is the build recipe for the kernel port, plus `import` helpers into an external Linux tree and a `test` target that builds the generated code in user space. It is the most important consumer of `freestanding.py`. Risk: many macro assumptions must stay synchronized with upstream source conditionals, and it manually deletes `huf_decompress_amd64.S`.
