# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/Config/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/Config/BUILD.gn`
This is LLVM’s major GN-side config-header and target-def generation hub: it generates `abi-breaking.h`, `config.h`, `llvm-config.h`, `Targets.h`, and multiple `*.def` target enumeration files. Important knobs include many declared/hardcoded feature flags, OS-based capability assumptions, target-enable booleans, and helper templates like `write_target_def_file`; the main risk is explicitly acknowledged in comments: GN does not probe features like CMake, so config/header truth can drift from the actual build environment.
