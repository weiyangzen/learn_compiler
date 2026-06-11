# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/output-limit.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/output-limit.yaml`
- Purpose: tests yaml2obj’s default 10 MB output-size limit and the `--max-size` override.
- Risks/integration: both oversized section data and oversized alignment gaps can trigger the limit, and `--max-size=0` disables it entirely.
