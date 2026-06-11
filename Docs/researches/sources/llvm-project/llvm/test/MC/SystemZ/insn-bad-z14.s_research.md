# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z14.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z14.s`
- Purpose: negative validation suite for z14/arch12 additions, especially new feature gates and tightened operand checks beyond z13.
- Important symbols/configuration: checks feature requirements such as `deflate-conversion`, `message-security-assist-extension9`, `miscellaneous-extensions-3`, `enhanced-sort`, `vector-enhancements-2`, `vector-packed-decimal-enhancement`; also validates ranges for immediate/displacement fields and register-pair restrictions on crypto/math ops.
- Dependencies: z14 feature predicate tables, per-instruction operand validators, and error-message stability.
- Integration role: ensures z14-only instruction families are neither accepted too early nor with out-of-range operands.
- Risks: broad but repetitive; relies on exact feature-name strings, so feature-renaming would create large diff churn.
- Study notes: compared with the z13 file, this one shows the next wave of architecture extensions, especially vector enhancement level 2 and packed-decimal enhancement behaviors.
