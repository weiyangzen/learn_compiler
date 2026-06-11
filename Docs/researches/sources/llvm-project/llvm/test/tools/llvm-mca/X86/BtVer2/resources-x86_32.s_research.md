# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-x86_32.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-x86_32.s`
- Purpose: 32-bit-only BtVer2 regression for legacy/obsolete x86 instructions and `leave`.
- Important configuration/symbols: `RUN` uses `-mtriple=i686-unknown-unknown`; most instructions are modeled with placeholder-like latency `100` and throughput `0.50`; `bound`, `into`, and `salc` are marked side-effecting; `leave` uniquely shows `MayLoad`.
- Dependencies/integration: ensures the 32-bit decoder/scheduler path still has entries for archaic instructions that modern code rarely uses but LLVM still parses/models.
- Risks/study notes: these are likely “minimal support” schedule entries rather than realistic microarchitectural characterizations. Treat them as coverage/ABI safety nets, not performance guidance; any cleanup of deprecated x86 op handling could affect this file disproportionately.
