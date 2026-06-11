# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/tools/lld/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/tools/lld/BUILD.gn`
Builds the `lld` driver executable and symlink/copy aliases (`lld-link`, `ld.lld`, `ld64.lld`, `wasm-ld`). Integration-wise this pulls together all backend libraries plus support/TargetParser and xar support, and the `assert_no_deps` guard against `Debuginfod` is a notable dependency hygiene check.
