# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl-diagnostics.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsl-diagnostics.s`
- Purpose: negative parser/validator coverage for `smlsl`.
- Key configuration: `not llvm-mc ... -mattr=+sme2` with `FileCheck` against exact diagnostic strings and source echo lines.
- Coverage: invalid vector list shapes, restricted indexed-vector register failures (`z0.h..z15.h` expected), invalid vector select register range (`w8..w11`), invalid select offsets, invalid matrix suffix (`za.s` required), and lane bounds checks (`[0, 7]`).
- Dependencies/integration: exercises assembler-side operand validation only; no objdump or round-trip path.
- Risks/study notes: diagnostics are matched verbatim, so wording changes in the assembler will break tests even if behavior stays correct. Useful as a map of operand constraints for `smlsl`.
