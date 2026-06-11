# Research: sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z13.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/insn-bad-z13.s`
- Purpose: massive negative test suite for z13/arch11 SystemZ instruction validation, covering unsupported feature gates, operand range checks, address-form restrictions, register-pair constraints, and arity errors.
- Important symbols/configuration: dual RUN lines for `-mcpu=z13` and `-mcpu=arch11`; checks feature names like `miscellaneous-extensions-2`, `message-security-assist-extension7/8`, `guarded-storage`, `vector-packed-decimal`, `vector-enhancements-1`, `test-pending-external-interrupt`; includes many vector, crypto, decimal, guarded-storage, and conversion instructions.
- Dependencies: tablegen-generated operand validators, feature predicates, addressing-mode matchers, and exact error diagnostics.
- Integration role: hardens the assembler frontend against accepting illegal z13-era encodings or misclassifying operand failures.
- Risks: sheer size makes it hard to maintain and easy to mask duplicated coverage; mostly syntax/validation oriented, not semantic encoding tests; very sensitive to wording changes.
- Study notes: this file is best used as an operand-rule reference. Repeated patterns reveal common validator families: lane-index bounds, displacement bounds, vector-addressing prohibitions, and register-pair requirements.
