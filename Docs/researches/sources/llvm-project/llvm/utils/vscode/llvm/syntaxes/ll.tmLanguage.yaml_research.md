# Research: sources/llvm-project/llvm/utils/vscode/llvm/syntaxes/ll.tmLanguage.yaml

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/vscode/llvm/syntaxes/ll.tmLanguage.yaml`
- Purpose: TextMate grammar source for LLVM IR syntax highlighting.
- Key symbols/config: large regex-based pattern set covering types, instructions, modifiers, globals/locals/metadata IDs, strings, labels, numeric constants, DWARF-ish constants, and lit directives (`RUN`, `CHECK`, `XFAIL`, etc.).
- Dependencies/integration: converted to JSON during `vscode:prepublish`; paired with `language-configuration.json` for editor behavior.
- Risks/study notes: regex grammar is snapshot-like and requires manual keyword maintenance as LLVM IR evolves; many patterns are broad alternations, so ordering matters for highlighting correctness.
