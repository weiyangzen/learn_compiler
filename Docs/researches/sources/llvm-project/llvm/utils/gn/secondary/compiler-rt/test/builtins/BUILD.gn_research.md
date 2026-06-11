# Research: sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/builtins/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/compiler-rt/test/builtins/BUILD.gn`
Configures builtins lit runs, deriving feature strings from `builtins_sources` and define-based test flags from `builtins_defines`, then wiring a Linux-only toolchain group and `check-builtins` action. Its integration role is compiler-rt builtins validation; the visible risk is likely a GN typo in `check-builtins`, which references `:lit_site_cfg($toolchain)` even though this file defines `builtins_mode_cfg`, so the study note is to verify whether that label exists elsewhere or this action is broken.
