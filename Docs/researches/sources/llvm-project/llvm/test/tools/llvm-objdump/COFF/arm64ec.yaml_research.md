# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/arm64ec.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/arm64ec.yaml`
- Purpose: Dual COFF fixtures verifying recognition and disassembly of mixed ARM64EC/ARM64X binaries using CHPE metadata code maps. The first document varies `Machine` between AMD64 and ARM64; the second is a negative test for an invalid code-map RVA.
- Dependencies/integration/risk/study notes: Key structures are `LoadConfig` with `CHPEMetadataPointer`, the `.data` code-map table entries, and disassembly expectations showing ARM64 and x64 bytes in different ranges. This is a strong study file for hybrid-ISA metadata routing and error reporting when CHPE RVAs are wrong.
