# Research: sources/llvm-project/llvm/tools/llvm-nm/CMakeLists.txt

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-nm/CMakeLists.txt`
- Purpose: build script for `llvm-nm` and optional `nm` symlink.
- Important symbols/config: links a wide object/symbolization/demangling stack, generates `Opts.inc` from `Opts.td`, and adds the host-tool setup via `setup_host_tool`; installs `nm -> llvm-nm` symlink when `LLVM_INSTALL_BINUTILS_SYMLINKS` is enabled.
- Dependencies: object-format, demangling, textapi, symbolization, target info/parsers, and generated option table.
- Integration role: standard LLVM command-line tool packaging for symbol-table inspection.
- Risks: broad link surface suggests feature-rich behavior; any option/schema changes in `Opts.td` require regenerated tables.
- Study notes: `intrinsics_gen` appears as an explicit dependency, so this tool consumes LLVM IR/bitcode-related symbol paths in addition to native object formats.
