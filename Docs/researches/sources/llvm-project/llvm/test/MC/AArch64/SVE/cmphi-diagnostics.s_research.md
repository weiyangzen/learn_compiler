# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmphi-diagnostics.s`
Negative assembler coverage for `cmphi` (unsigned-higher compare). It locks down restricted predicate rules (`p0..p7`, `/z` only), element-width validation, immediate range `[0, 127]`, and movprfx sequencing diagnostics; the main risk is brittle dependence on exact diagnostic wording and operand-class validation order.
