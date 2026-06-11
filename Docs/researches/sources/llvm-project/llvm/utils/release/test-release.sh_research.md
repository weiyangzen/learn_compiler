# Research: sources/llvm-project/llvm/utils/release/test-release.sh

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/release/test-release.sh`
- Purpose: end-to-end release-candidate tester that downloads source tarballs, performs 3-stage bootstrap builds, runs `check-all` and optionally test-suite, compares phase-2/phase-3 object files, and packages the result.
- Key symbols/config: many feature toggles (`do_rt`, `do_libs`, `do_openmp`, `do_mlir`, `do_flang`, etc.); `export_sources()`, `configure_llvmCore()`, `build_llvmCore()`, `test_llvmCore()`, `clean_RPATH()`, and `package_release()` drive the workflow; `projects` and `runtimes` are built from the enabled flags.
- Dependencies / risks / study notes: very large mutable shell script with many platform branches and external tool requirements (`cmake`, `make`/`ninja`, `chrpath`, `file`, `objdump`, Python venv, curl, tar/xz/gzip); extensive unquoted path handling; designed for release-manager workflows rather than generic CI; useful study point is the phased bootstrap model and optional CMake-cache shortcut.
