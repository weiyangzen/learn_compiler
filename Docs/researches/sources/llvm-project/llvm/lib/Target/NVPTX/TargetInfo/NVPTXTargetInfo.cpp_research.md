# Research: sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/NVPTXTargetInfo.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/TargetInfo/NVPTXTargetInfo.cpp`
- Purpose: registers the 32-bit and 64-bit NVPTX targets with LLVM’s target registry.
- Important symbols: `getTheNVPTXTarget32`, `getTheNVPTXTarget64`, and `LLVMInitializeNVPTXTargetInfo`.
- Dependencies: `TargetRegistry` and `Triple::{nvptx,nvptx64}`.
- Integration: this is the entry point looked up by LLVM target initialization; without it, the backend exists in source but cannot be discovered by tools.
- Study notes: both targets share the backend name string `"NVPTX"` while exposing distinct triples and user-visible target names `"nvptx"` / `"nvptx64"`.
