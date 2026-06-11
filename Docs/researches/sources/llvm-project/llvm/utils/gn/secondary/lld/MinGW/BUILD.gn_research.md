# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/MinGW/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/MinGW/BUILD.gn`
Defines the MinGW backend/driver shim as `lldMinGW`, depending primarily on COFF, Common, and LLVM option/support code. It is intentionally small and mostly driver-facing; the study note is that MinGW is layered over COFF rather than being a separate object-format backend.
