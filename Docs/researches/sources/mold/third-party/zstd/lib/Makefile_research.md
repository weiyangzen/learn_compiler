# Research: sources/mold/third-party/zstd/lib/Makefile

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/Makefile`
- Purpose/role: top-level build/install logic for libzstd static and shared libraries, parameterized by feature toggles like `ZSTD_LIB_COMPRESSION`, `ZSTD_LIB_DECOMPRESSION`, `ZSTD_LIB_DICTBUILDER`, and `ZSTD_LIB_DEPRECATED`. It assembles source lists from `libzstd.mk`, supports cached object directories keyed by flags, switches default threading policy by library kind, and handles platform-specific soname / extension rules.
- Risks/study notes: threading semantics are subtle: dynamic builds default to `-DZSTD_MULTITHREAD` and `-pthread`, static builds default to single-threaded unless `-mt` is requested. Installation and pkg-config generation are extensive; when studying ABI/build behavior, this file is the main source for which objects, flags, and symlink names get exposed.
