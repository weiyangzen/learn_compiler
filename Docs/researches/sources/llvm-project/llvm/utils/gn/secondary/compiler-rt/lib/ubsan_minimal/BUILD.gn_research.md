# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/ubsan_minimal/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/lib/ubsan_minimal/BUILD.gn`
Builds the minimal UBSan runtime as a single complete static library with `ubsan_minimal_handlers.cpp`. The main ABI-relevant knob is `SANITIZER_COMMON_NO_REDEFINE_BUILTINS`, and there are no deps beyond runtime output-path machinery; it is intentionally small, so the study note is that functionality is handler-only and far narrower than full UBSan.
