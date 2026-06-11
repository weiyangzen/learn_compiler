# Research: sources/llvm-project/llvm/utils/sysroot.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/sysroot.py`
- Purpose: creates a “fake” sysroot that points at local SDK/install trees and prints the matching CMake flags to use it.
- Key symbols/config: only subcommand is `make-fake --out-dir`; Windows mode creates junctions for Windows SDK, VC, and DIA SDK; Darwin mode symlinks resolved SDK paths from `xcrun`; other platforms symlink `/`.
- Dependencies / risks / study notes: depends on platform tools/environment like `vswhere`, `mklink`, and `xcrun`; assumes the output directory does not already exist; useful as build-environment glue, especially for compiler-rt and cross-ish local builds.
