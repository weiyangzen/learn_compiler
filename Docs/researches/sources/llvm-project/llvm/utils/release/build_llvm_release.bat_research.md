# Research: sources/llvm-project/llvm/utils/release/build_llvm_release.bat

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/build_llvm_release.bat`
- Purpose: Windows release-packaging pipeline for LLVM installers and archives, including dependency bootstrapping, multi-stage builds, testing, packaging, and optional PGO.
- Key symbols/config: `common_cmake_flags` centralizes the release configuration; `do_build_32`, `do_build_64_common`, `do_build_libxml`, `do_build_zlib`, `do_build_zstd`, and `do_generate_profile` break the flow into stages; `--x86/--x64/--arm64`, `--skip-checkout`, `--local-python`, and `--force-msvc` control variants and toolchain choice.
- Dependencies / risks / study notes: requires Visual Studio, CMake, Ninja, 7-Zip, curl, Python, Perl, NSIS, and GNU-style helpers (`mv`, `head`) per comments; hardcodes Python 3.11 install locations unless `--local-python` is used; many tests are disabled for 32-bit builds; `LIT_FILTER_OUT` is declared but unused in the visible file; quoting is inconsistent, so spaces in paths are a recurring risk.
