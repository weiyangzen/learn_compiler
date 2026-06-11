# Research: sources/llvm-project/llvm/test/Unit/lit.site.cfg.py.in

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Unit/lit.site.cfg.py.in`
Purpose: CMake template generating the site-specific unit-test lit config. Important config: fills in source/build/tool/shlib paths, build mode, and `LLVM_GTEST_RUN_UNDER`, then calls `lit_config.load_config` on `test/Unit/lit.cfg.py`. Dependencies/integration: generated during configuration and consumed by lit; it provides the concrete paths the generic unit config needs. Risks/study notes: small but essential bootstrap layer.
