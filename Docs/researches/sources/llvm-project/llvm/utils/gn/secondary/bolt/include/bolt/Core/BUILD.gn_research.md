# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/include/bolt/Core/BUILD.gn

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/include/bolt/Core/BUILD.gn`
Purpose: Generates BOLT target-definition glue for supported backends under GN. Important logic filters `llvm_targets_to_build` down to `AArch64`, `RISCV`, and `X86`, then uses `write_target_def_file("TargetConfig.def")` with `key = "BOLT_ENUM_TARGETS"` and `value = "BOLT_TARGET"`; integration is with BOLT’s generated `TargetConfig.def`. Risk is low; the main study note is that backend support is explicitly whitelisted here.
