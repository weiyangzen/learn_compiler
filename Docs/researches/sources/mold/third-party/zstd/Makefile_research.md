# Research: sources/mold/third-party/zstd/Makefile

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/Makefile`
- **Purpose / symbols:** Primary build/test orchestrator for zstd. Defines main directories, default targets (`lib-release`, `zstd-release`), convenience targets (`all`, `check`, `test`, `examples`, `contrib`, `install`, `clean`), many compiler/arch test targets, sanitizer flows, apt install helpers, and CMake/Meson/C standard compatibility targets.
- **Dependencies / role / risks / notes:** This file is the integration spine for library, programs, tests, contrib tools, and CI workflows. Key knobs include `MOREFLAGS`, `CFLAGS`, `CC`, `QEMU_SYS`, `FUZZER_FLAGS`, `HAVE_LZ*`, and OS detection for install support. Risk is very high conditional complexity and many distro-specific assumptions; as research, trace how CI targets map back into this file before reading sub-Makefiles.
