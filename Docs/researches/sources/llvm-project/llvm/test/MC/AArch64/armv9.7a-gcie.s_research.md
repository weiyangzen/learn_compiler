# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-gcie.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-gcie.s`
- Purpose: broad coverage for Armv9.7-A `FEAT_GCIE`, including new GIC/GSB instructions and many system-register aliases.
- Important symbols/configuration: gated with `-mattr=+gcie`; tests `ICC_*`, `ICV_*`, `ICH_*`, many PPI/domain/priority registers, `GIC` ops (`CDAFF`, `CDDI`, `VDAFF`, `LDAFF`, etc.), `GICR` ops (`CDIA`, `CDNMIA`), and `GSB SYS/ACK`.
- Dependencies: multiple execution modes validate assembly, disassembly with and without `+gcie`, error-on-missing-feature, and round-trip re-encoding. `CHECK-UNKNOWN` often expects fallback `sys`/`sysl` forms when `gcie` is disabled for disassembly.
- Integration role: acts as the main ABI-facing regression for GCIE naming, feature gating, aliasing, and low-level opfield encodings across current/virtual/logical interrupt domains.
- Risks/study notes: large alias surface means this file is sensitive to pretty-printer policy. The explicit comment that `ICV_*` shares `ICC_*` encodings is important: assembly accepts virtual names, but disassembly canonicalizes to `ICC_*`, so this test documents canonical-name behavior as much as encoding.
