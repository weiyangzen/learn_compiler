# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/sanitizer_common/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/sanitizer_common/BUILD.gn`
Defines the shared sanitizer support corpus as `source_set("sources")`, plus Windows thunk-only variants and a stub `nolibc_sources` target for libc-free builds. Key configuration is the switch from `llvm_code` to `crt_code`, pthread dependency, Linux/Android `dl` and Linux `rt` linkage, and the enormous cross-platform source list; this is a foundational dependency for TSan/UBSan and others, so study how platform files are split, and note the risk that `nolibc_sources` is intentionally unreferenced and only exists to satisfy source-list sync tooling.
