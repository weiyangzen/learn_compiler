# Research: sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.site.cfg.in

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.site.cfg.in`
- Purpose: site-config template for `mlgo-utils` lit tests.
- Important symbols/config: sets `config.src_root`, `config.obj_root`, `config.llvm_tools_dir`, initializes `lit.llvm`, then loads `tests/lit.cfg`.
- Dependencies: lit site-config header injection, configured LLVM source/binary/tool paths.
- Integration role: generated build-tree entrypoint that ties generic suite config to a specific build.
- Risks: template correctness is essential for tool/path substitutions.
- Study notes: this is standard two-layer lit config structure: site config sets paths, local config sets suite behavior.
