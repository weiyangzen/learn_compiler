# Research: sources/llvm-project/llvm/test/lit.site.cfg.py.in

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/lit.site.cfg.py.in`
Purpose: CMake template generating the site-specific top-level LLVM lit config. Important config: materializes dozens of build variables including triples, source/build roots, tools/libs/plugin directories, enabled targets, sanitizer/backtrace/thread/plugin flags, model-generation flags, CAS/OpenCSD support, then calls `lit.llvm.initialize` and loads `test/lit.cfg.py`. Dependencies/integration: this is the concrete handoff from CMake configuration to lit runtime. Risks/study notes: almost all per-test gating in the suite ultimately depends on these values being correctly substituted.
