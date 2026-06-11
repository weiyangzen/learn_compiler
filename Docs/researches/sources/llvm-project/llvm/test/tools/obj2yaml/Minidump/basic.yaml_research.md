# Research: sources/llvm-project/llvm/test/tools/obj2yaml/Minidump/basic.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/Minidump/basic.yaml`
Purpose: broad round-trip test for minidump YAML/object conversion and `-o` output parity. Important structures: `SystemInfo`, Linux-specific streams (`LinuxAuxv`, `LinuxMaps`), `ModuleList`, `ThreadList`, `Exception`, `MemoryList`, `Memory64List`, and `MemoryInfoList`; checks normalization of numbers and some quoting differences on re-dump. Integration role: end-to-end schema coverage for many stream types in one fixture. Risk/study note: because the check file tolerates output normalization, it is better for serializer stability than byte-exact formatting.
