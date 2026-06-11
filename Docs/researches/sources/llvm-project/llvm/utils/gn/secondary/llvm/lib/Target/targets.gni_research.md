# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets.gni`
Purpose: central GN configuration for which LLVM targets exist and which are built. Key symbols/config: `llvm_targets_to_build` arg with `"host"`, `"all"`, or `"experimental"` behaviors; lists stable targets; derives `native_target` from `host_cpu`; validates chosen targets and sets boolean flags like `llvm_build_X86`; computes `supported_android_toolchains` from enabled targets and `android_ndk_path`. Integration: imported widely by target groups, tests, and tools. Risks/study: target validation hardcodes supported names and host mapping, so adding new backends requires updates here.
