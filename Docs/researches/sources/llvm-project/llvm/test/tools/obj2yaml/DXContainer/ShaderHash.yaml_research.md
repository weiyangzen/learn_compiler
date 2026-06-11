# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderHash.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderHash.yaml`
Purpose: validates structured dumping of a `HASH` part into `IncludesSource` plus 16-byte `Digest`. Important integration detail is automatic header computation (`FileSize`, `PartOffsets`) alongside typed-part decoding; risk is endian/packing errors in digest extraction.
