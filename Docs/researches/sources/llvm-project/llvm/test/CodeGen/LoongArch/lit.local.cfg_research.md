# Research: sources/llvm-project/llvm/test/CodeGen/LoongArch/lit.local.cfg

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/CodeGen/LoongArch/lit.local.cfg`
- Purpose: configures LoongArch codegen test discovery and adds an `extract-section` substitution with little-endian mode.
- Key symbols/config: custom `config.suffixes`, `extract_section_path`, substitution using `config.python_executable`, and `"LoongArch"` target gate.
- Dependencies/integration: lit plus `utils/extract-section.py`.
- Risks/study notes: the substitution encodes endian assumptions explicitly; helper script path must track source-tree layout.
