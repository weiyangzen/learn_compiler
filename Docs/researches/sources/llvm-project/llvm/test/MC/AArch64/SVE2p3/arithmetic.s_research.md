# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic.s`
- Purpose: MC assembler/disassembler coverage for new SVE2p3/SME2p3 arithmetic ops: `addqp`, `addsubp`, `sabal`, `uabal`, and predicated `subp`.
- Important symbols/configuration: dual feature gating via `-mattr=+sve2p3` and `+sme2p3`; `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN` validate accepted syntax, exact bytes, missing-feature diagnostics, and fallback disassembly.
- Dependencies/integration: exercises `llvm-mc`, object emission, `llvm-objdump`, and re-disassembly round-trip; `movprfx` pairs probe interaction with destructive/update forms.
- Risks/study notes: coverage is boundary-oriented (`z0`/`z31`, all element widths, `p0`/`p7`) but mostly positive-path; useful for studying opcode-field changes across element sizes and how feature-disabled decoding becomes `<unknown>`.
