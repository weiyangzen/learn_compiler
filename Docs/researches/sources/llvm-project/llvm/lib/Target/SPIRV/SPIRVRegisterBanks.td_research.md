# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBanks.td

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVRegisterBanks.td`
- Purpose: tablegen source defining the SPIR-V register banks.
- Important symbols/configuration: `TYPERegBank` for `[TYPE]` and `IDRegBank` for `[ID]`.
- Dependencies: consumed by tablegen to produce `SPIRVGenRegisterBank.inc`.
- Integration role: underpins the bank separation used by instruction selection and `SPIRVRegisterBankInfo`.
- Risks: comment notes bank distinction is required even with register-bank selection disabled, so collapsing these would break selector regclass checks.
- Study notes: this is intentionally tiny because the backend models IDs/types rather than a real hardware bank topology.
