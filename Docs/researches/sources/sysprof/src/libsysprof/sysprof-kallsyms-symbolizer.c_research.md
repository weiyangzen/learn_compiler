# Research: sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-kallsyms-symbolizer.c`
- Purpose: kernel-address symbolizer backed by `/proc/kallsyms` or a caller-supplied stream.
- Key symbols: `KernelSymbol { address, name }`; async prepare parses lines, optionally Rust-demangles `_RN...`, deduplicates adjacent duplicate addresses, sorts, and computes `[low, high)` bounds; `symbolize()` binary-searches for containing symbol and falls back to `"In Kernel+0x..."`.
- Dependencies/integration: uses `GDataInputStream`, timsort, shared `SysprofStrings`, and the base symbolizer API; document lookup falls back to `sysprof_document_lookup_file("/proc/kallsyms")`.
- Risks/study notes: parser silently skips malformed lines; binary search correctness relies on the zero-terminated `GArray` allocation pattern; fallback symbols are explicitly marked `is_fallback = TRUE`.
