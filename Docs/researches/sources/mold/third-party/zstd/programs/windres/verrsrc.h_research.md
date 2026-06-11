# Research: sources/mold/third-party/zstd/programs/windres/verrsrc.h

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/windres/verrsrc.h`
Purpose: minimal Windows resource constants needed to build `zstd.res` from a resource script. Key symbols: `VS_VERSION_INFO`, `VS_FFI_FILEFLAGSMASK`, `VOS_NT_WINDOWS32`, `VFT_DLL`, `VFT2_UNKNOWN`. Dependencies: none. Integration: binary/resource-tooling support for Windows builds. Risks/study notes: intentionally sparse; any resource-script expansion may need more Win32 defines elsewhere.
