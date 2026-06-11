# Research: sources/llvm-project/llvm/tools/llvm-mt/llvm-mt.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mt/llvm-mt.cpp`
- Purpose: platform-independent manifest merger roughly compatible with Microsoft `mt.exe`.
- Important symbols/config: generated `CvtResOptTable` parses options case-insensitively; invalid positional options are rejected with nearest-match suggestions; unsupported options emit warnings; manifests are merged through `windows_manifest::WindowsManifestMerger`; `/notify_update` compares merged output against existing output file and returns a special exit code if contents changed.
- Dependencies: LLVM option/driver support, `MemoryBuffer`, `FileOutputBuffer`, `WindowsManifestMerger`, and platform macros `LLVM_ON_UNIX` / `_WIN32`.
- Integration role: standalone tool that merges one or more manifest files and writes output in place or to `/out:`.
- Risks: `/notify_update` exit code is platform-specific and conditional, so callers must know both conventions. Output-file equality check uses raw byte comparison on buffers; formatting-only differences from the merger matter.
- Study notes: when only one input manifest is supplied and `/out:` is omitted, the tool edits the same path in place by design.
