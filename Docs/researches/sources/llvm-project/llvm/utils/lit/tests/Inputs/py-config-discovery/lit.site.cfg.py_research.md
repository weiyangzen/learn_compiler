# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/py-config-discovery/lit.site.cfg.py

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/py-config-discovery/lit.site.cfg.py`
Site config that sets `test_exec_root` to its own directory, points `test_source_root` at sibling `discovery`, then delegates to that suite’s `lit.cfg` with `lit_config.load_config`. Purpose is validating `.py`-suffixed config discovery and exec-root/source-root decoupling. Risk/study note: all path math is relative to the site config location.
