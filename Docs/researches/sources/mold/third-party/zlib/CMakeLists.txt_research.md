# Research: sources/mold/third-party/zlib/CMakeLists.txt

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/CMakeLists.txt`
- Primary CMake build definition for vendored zlib 1.3.1. It probes platform features, configures generated headers/pkg-config metadata, builds shared and static libraries, and optionally builds example executables/tests.
- Important symbols/config: `VERSION "1.3.1"`, `ZLIB_BUILD_EXAMPLES`, install dir cache vars, feature probes (`HAVE_OFF64_T`, `HAVE_FSEEKO`, `Z_HAVE_UNISTD_H`), source/header sets (`ZLIB_SRCS`, `ZLIB_PUBLIC_HDRS`, `ZLIB_PRIVATE_HDRS`), and shared-library properties like `SOVERSION 1` and `VERSION ${ZLIB_FULL_VERSION}`.
- Dependencies/integration: uses CMake modules like `CheckTypeSize` and `CheckFunctionExists`; generates `zconf.h` and `zlib.pc`; shared `zlib` gets `DEFINE_SYMBOL ZLIB_DLL`; Unix shared builds rename outputs to `libz*` and may apply `zlib.map` as a version script.
- Risks/study notes: it mutates source-tree `zconf.h` during out-of-source builds if present, which is unusual and potentially surprising; it exposes ABI-sensitive behavior via generated `zconf.h`, symbol versioning, and Windows resource/object handling.
