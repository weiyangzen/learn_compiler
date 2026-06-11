# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/IR/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/IR/BUILD.gn`
Generates many IR-facing TableGen artifacts: attributes, runtime libcalls, intrinsic impl/enums, and per-architecture intrinsic enum headers via a helper template. Its integration role is fundamental public-header generation for LLVM IR, and the main study note is the `public_tablegen` group, which deliberately over-exports several arch intrinsic outputs to satisfy header users even outside `//llvm/lib/IR`.
