# Research: sources/llvm-project/llvm/test/MC/VE/VST.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VST.s`
Very broad vector store-family test: `vst`, `vstu`, `vstl`, `vst2d`, `vstu2d`, `vstl2d`, each with `.nc`, `.ot`, and optional explicit mask registers. Dependencies are vector memory opcode tables, mask defaulting, and address parser. Role is foundational vector-store coverage and one of the most ABI-relevant VE MC tests here. Risk: many sibling opcodes and modifier combinations mean this file is sensitive to table or pretty-printer churn.
