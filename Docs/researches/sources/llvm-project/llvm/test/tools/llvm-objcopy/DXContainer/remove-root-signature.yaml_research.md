# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/remove-root-signature.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/DXContainer/remove-root-signature.yaml`
Purpose: tests removing the semantic `RTS0` root-signature part from a real DXContainer. Important symbols/configuration: expected `FileSize=1948`, `PartCount=6`, updated offsets, and absence of `RTS0`. Dependencies/integration: confirms semantic parts are removable like generic ones while preserving the rest of the shader container. Risks/study notes: this is a likely real-world use case, unlike the fake-header tests.
