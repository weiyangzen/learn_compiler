# Research: sources/llvm-project/llvm/test/MC/AArch64/arm-poe2.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm-poe2.s`
- Purpose: broad MC coverage for FEAT_POE2 system registers and instructions, plus `tchange*` and large `plbi` alias families.
- Important symbols/configuration: includes many `mrs`/`msr` aliases for new registers, `tchangef`/`tchangeb` register and immediate forms with optional `nb`, and extensive `plbi` op variants with and without register operands and `nxs` suffixes.
- Dependencies/integration: assembler/disassembler/objdump round-trip under `+poe2`; disabled-feature paths often disassemble as raw `sys`/unknown encodings while assembler errors mention specific aliases.
- Risks/study notes: this is mostly a table-driven conformance corpus. It is valuable for register-name spellings and encoding bytes, but not for behavior; pair it with diagnostics files for operand rules.
