# Research: sources/llvm-project/llvm/utils/Target/ARM/analyze-match-table.py

Source group: `group-007285-6bc757bb6d76`
Grouped report: `Docs/researches/groups/group-007285-6bc757bb6d76_research.md`

## `sources/llvm-project/llvm/utils/Target/ARM/analyze-match-table.py`
Ad hoc analysis script for generated ARM asm matcher tables. It text-parses `ARMGenAsmMatcher.inc`, extracts `MatchTable` entries, groups operand-kind flags by mnemonic, then prints boolean expressions for mnemonics that support carry-setting outputs and those lacking condition-code operands.

Its dependencies are the generated file layout, `llvm-config --obj-root`, and `lit.Util.capture` when no path is passed. The script is intentionally brittle: parsing is done with string splitting against a specific initializer format rather than a real parser.
