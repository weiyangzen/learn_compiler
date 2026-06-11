# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssra.s`
Purpose: positive MC regression for `ssra` on `.b/.h/.s/.d`, including min/max immediates and one `movprfx`-preceded case. Config/deps: `llvm-mc`/`llvm-objdump` with `-triple=aarch64`, `+sve2` and `+sme`, `FileCheck` prefixes for mnemonic text, literal encodings, feature-gate error text, and `<unknown>` disassembly without SVE2. Risks/study notes: immediate range is lane-width-dependent and MOVPRFX compatibility is explicitly part of the contract here.
