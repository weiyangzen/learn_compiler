# Research: sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/DependencyDump.py

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-libtool-darwin/Inputs/DependencyDump.py`
Purpose: helper script that decodes the binary format emitted by `libtool`/`llvm-libtool-darwin -dependency_info` into textual records for `FileCheck`. Important byte tags are `0x00 -> version`, `0x10 -> input-file`, `0x11 -> not-found`, and `0x40 -> output-file`; strings are read until the next NUL. Dependencies are Python I/O and an agreed binary record format. Integration role: turns opaque binary dependency blobs into stable text assertions for tests. Risk/study note: it assumes ASCII payloads and recognized tag bytes; unknown tags are silently treated as raw record starts.
