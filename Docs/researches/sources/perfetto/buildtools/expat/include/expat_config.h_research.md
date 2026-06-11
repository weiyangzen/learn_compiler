# Research: sources/perfetto/buildtools/expat/include/expat_config.h

Source group: `group-007457-defc3fc010d9`
Grouped report: `Docs/researches/groups/group-007457-defc3fc010d9_research.md`

## `sources/perfetto/buildtools/expat/include/expat_config.h`
- Purpose: checked-in Expat configuration header, apparently generated from autotools inputs and then vendored.
- Important configuration: hardcodes little-endian `BYTEORDER 1234`, Expat version `2.6.2`, feature macros such as `XML_CONTEXT_BYTES 1024`, `XML_DEV_URANDOM`, `XML_DTD`, `XML_GE`, `XML_NS`, and host-availability macros for common POSIX headers/syscalls.
- Dependencies: intended for Expat compilation; the companion Bazel `expat_config` target exposes it.
- Integration role: supplies compile-time platform/config assumptions without running `configure`, enabling hermetic builds.
- Risks: because it is pre-generated, it may be wrong for some non-POSIX or big-endian targets. Several optional randomness macros are commented out, so behavior depends on this frozen snapshot rather than live detection.
- Study notes: this file is ABI-relevant because parser features and platform paths are chosen at compile time here.
