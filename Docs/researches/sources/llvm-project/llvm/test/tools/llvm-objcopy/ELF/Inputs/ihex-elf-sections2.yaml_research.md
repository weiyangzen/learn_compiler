# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/ihex-elf-sections2.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/Inputs/ihex-elf-sections2.yaml`
Purpose: second IHex fixture for edge cases around 32-bit addressability and sign-extended addresses. Important symbols/configuration: one section at sign-extended 32-bit address, one straddling 32-bit range boundary, and one entirely outside range. Dependencies/integration: tests whether IHex conversion can emit or reject data based on address fit. Risks/study notes: addresses are chosen to stress signed/unsigned boundary handling.
