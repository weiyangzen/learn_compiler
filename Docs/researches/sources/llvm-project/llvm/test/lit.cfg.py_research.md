# Research: sources/llvm-project/llvm/test/lit.cfg.py

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/lit.cfg.py`
Purpose: the main LLVM lit suite configuration. Important symbols/config: sets `config.name = "LLVM"`, chooses `ShTest` with optional internal shell and `extra_substitutions` for profcheck, defines default suffixes/excludes, wires PATH and other environment variables via `llvm_config`, populates tool substitutions for a large set of LLVM binaries, computes platform-specific features (`llvm-64-bits`, byte order, `plugins`, `debug_frame`, `thread_support`, `ptxas-*`, `ld_plugin`, `host-unwind-supports-jit`, etc.), and conditionally installs update-test plugins. Dependencies/integration: central integration layer for almost every LLVM regression test; it depends on `lit`, `lit.llvm`, configured paths from the site file, host tools, and platform probes through `subprocess`. Risks/study notes: this file is policy-heavy and has many side effects; subtle environment or feature-detection drift can disable whole test families, and profcheck mode adds especially broad exclusions/substitutions.
