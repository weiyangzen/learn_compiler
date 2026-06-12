# Research: sources/llvm-project/mlir/utils/clang-tidy/apply-clang-tidy.sh

## Purpose
`apply-clang-tidy.sh` automates applying clang-tidy fixes over MLIR C++ files one check/file pair at a time, validating with Ninja, and committing successful NFC changes.

## Important APIs and Data Structures
Shell entry points include arguments `<build dir> <file-or-dir> [rejects-dir] [checks]`, environment variables `CLANG_TIDY` and `TIMING_TIDY`, helper `ensure_clean_build`, `clang-tidy -fix -fix-errors`, `git clang-format`, `ninja check-mlir`, and `git commit`.

## Control Flow
The script validates arguments and tool paths, enumerates `.cpp` files, detects checks unless provided, resets the tree and verifies a clean build, applies all fixes once to discover emitted check names, then reruns each check individually from a clean state. Successful check/file diffs are formatted, tested, and committed; failures save logs and reject diffs.

## Dependencies
Depends on Bash, git, clang-tidy, git-clang-format, Ninja, an LLVM/MLIR build directory, and a rejects directory when failures must be recorded.

## Integration Points
This utility supports MLIR maintenance workflows for mechanical clang-tidy cleanups guarded by build/test validation.

## Risks
It runs `git reset --hard HEAD` internally, so it is destructive to uncommitted work. The script assumes build artifacts and TableGen `.inc` files can be deleted/regenerated and that commit creation is desired.

## Test and Build Signals
Useful signals are clean `check-mlir-build-only`, per-check `check-mlir` success, generated commit messages, and reject logs/diffs for failed checks.
