# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBanks.td

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBanks.td`
- Purpose: TableGen source defining the GlobalISel register banks for PowerPC.
- Important symbols: `GPRRegBank`, `FPRRegBank`, `VECRegBank`, and `CRRegBank`.
- Integration: feeds `PPCGenRegisterBank.inc` and related generated bank metadata used by the register-bank info class.
- Risks: the bank-class coverage is intentionally sparse in `.td` form, with some extra class-to-bank mapping patched in C++ (`getRegBankFromRegClass`), so the authoritative picture is split between generated and handwritten code.
- Study notes: `FPRRegBank` is defined from `VSSRC`, which reflects PowerPC’s overlapping VSX/FPR register view rather than a simple scalar-FPR-only model.
