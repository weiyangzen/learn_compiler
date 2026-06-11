# Research: sources/llvm-project/llvm/test/tools/obj2yaml/MachO/raw-linkedit.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/MachO/raw-linkedit.yaml`
Purpose: round-trip test for Mach-O binaries with raw `__LINKEDIT` bytes preserved. Important pieces: explicit `LC_DYLD_CHAINED_FIXUPS`, exports trie, symbol/string tables, and a top-level `__LINKEDIT` hex blob checked with `--raw-segment=linkedit`. Integration role: protects raw-segment dumping, especially when structured decoding is incomplete or intentionally bypassed. Risk/study note: this is ABI-sensitive; offsets and command sizes must stay internally consistent.
