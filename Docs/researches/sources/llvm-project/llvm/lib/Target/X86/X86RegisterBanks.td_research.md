# Research: sources/llvm-project/llvm/lib/Target/X86/X86RegisterBanks.td

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86RegisterBanks.td`
- `Purpose:` TableGen declaration of GlobalISel-style register banks for X86.
- `Important symbols/config:` `GPRRegBank` for `[GR64]`, `VECRRegBank` for `[VR512]`, `PSRRegBank` for pseudo FP banks `[RFP32, RFP64, RFP80]`.
- `Dependencies:` `RegisterBank` TableGen class and register classes defined elsewhere.
- `Integration role:` supplies the coarse bank partitioning used by register-bank selection and related GlobalISel infrastructure.
- `Risks:` intentionally minimal; bank coverage is broad rather than fine-grained, so later mapping logic elsewhere must refine subregister/class details. Missing banks here would block bank selection for affected classes.
- `Study notes:` this file is declarative scaffolding. The notable design choice is that vector state is represented as one `VECR` bank rooted at `VR512`, implying smaller vector classes are expected to map through that hierarchy.
