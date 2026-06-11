# Research: sources/llvm-project/llvm/test/tools/obj2yaml/Archives/regular.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/Archives/regular.yaml`
Purpose: regression matrix for archive dumping, covering empty archives, multi-member regular archives, non-regular/thin archive rejection, truncated headers/data, bad size parsing, and padding-byte emission rules. Key fields are `!Arch`, `Members`, per-member metadata (`Name`, `LastModified`, `UID`, `GID`, `AccessMode`, `Size`, `Terminator`, `Content`, `PaddingByte`); dependencies are `yaml2obj`, `obj2yaml`, `FileCheck`, `diff`, and `count`, and the main risk surface is default-elision/formatting drift or wrong error text/offsets for malformed archives.
