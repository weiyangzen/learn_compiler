# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/llvm-lit/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/llvm-lit/BUILD.gn`
Generates `llvm-lit` via `write_cmake_config`, imports many project-specific `*_lit_site_cfg_files.gni`, depends on `llvm-config` and all site-config targets, and synthesizes `LLVM_LIT_CONFIG_MAP` with path-mapping code. Role is packaging lit as a configured multi-project test runner. Risk/study: this file is all about cross-project path/config plumbing and is easy to break with layout changes.
