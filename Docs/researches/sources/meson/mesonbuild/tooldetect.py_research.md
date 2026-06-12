# Research: sources/meson/mesonbuild/tooldetect.py

## Purpose
Centralizes discovery of external build/developer tools used by Meson, including coverage tools, Ninja, scan-build, clang-format, clang-tidy, and clang-apply-replacements.

## Important APIs/Data Structures
Coverage functions include `detect_gcovr`, `detect_lcov`, `detect_llvm_cov`, `compute_llvm_suffix`, `detect_lcov_genhtml`, and `find_coverage_tools`. Build/tool functions include `detect_ninja`, `detect_ninja_command_and_version`, `get_llvm_tool_names`, `detect_scanbuild`, `detect_clangformat`, `detect_clangtidy`, and `detect_clangapply`.

## Control Flow
Detection generally tries environment overrides first where supported, then executable name candidates, runs version commands when needed, compares versions, logs optional findings, and returns command lists or `None`/empty lists on failure.

## Dependencies
Uses Meson `coredata`, `mesonlib`, `mlog`, `ExternalProgram`, `MachineChoice`, `Popen_safe`, version comparison/search helpers, `quote_arg`, and `split_args`.

## Integration Points
Used by coverage generation, scan-build integration, Ninja backend/tool setup, and clang-family developer tooling.

## Risks
Tool naming is platform/distribution-dependent. LLVM suffix search is manually maintained and can become stale. Some functions return tuples with `None` values while others return lists, so callers must respect each contract.

## Test/Build Signals
Tests should mock `PATH`, environment variables, and subprocess output to verify version filtering, logging, fallback names, and return shapes. Build signals include correct tool discovery in setup and developer commands.
